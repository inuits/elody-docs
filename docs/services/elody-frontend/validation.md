# Validation

Validation rules live in one place per client: a **validation registry** in the
GraphQL service. Forms read their rules from it, and filters use it to know
which fields are always filled. A rule written once applies to every edit form,
create form and filter of that entity type.

Rules can still be set on a single form field in a query. Use that for rules
that belong to one form rather than to the entity type, such as an upload form
or a search form.

## The registry

A module contributes its rules through `defineElodyModule`. The registry is
keyed by entity type, then by metadata key:

```ts
// src/validationRules.ts
import type { ValidationRulesRegistry } from "@elody/base-graphql";

const required = { value: ["required"] };

export const garageValidationRules: ValidationRulesRegistry = {
  customer: {
    first_name: required,
    last_name: required,
    email: { value: ["email"] },
  },
  car: {
    licence_plate: {
      value: ["required", "regex:/^[0-9]-[A-Z]{3}-[0-9]{3}$/"],
      fastValidationMessage: "validation.licence-plate",
    },
    vin: { value: ["regex:/^[A-HJ-NPR-Z0-9]{17}$/"] },
  },
  part: {
    part_number: required,
    name: required,
    price: { value: ["min_value:0"] },
  },
  workOrder: {
    title: required,
    for_car: { value: ["has_required_relation:1:for_car:true"] },
  },
};
```

```ts
// src/garageModule.ts
const garageModule = defineElodyModule({
  name: "garageModule",
  // ...
  validationRules: garageValidationRules,
});
```

- The entity type is the entity's `type` as the collection service stores it
  (`workOrder`, not the GraphQL type `WorkOrder`).
- The key is the field's metadata key: its `key(input:)` if the query sets one,
  otherwise its alias.
- When several modules define the same field, the module listed later replaces
  that field's entry as a whole.
- The registry is a static object in memory. Looking up a rule costs nothing and
  never calls the collection service.

## Writing rules

Every rule is one string in the `value` list. Parameters follow the rule name
after a colon.

| Rule | Description | Example | The example checks |
|---|---|---|---|
| `required` | The field must have a value. No parameters. | `"required"` | The field is not empty. |
| `email` | The value must be an email address. No parameters. | `"email"` | `jan@garage.be` passes, `jan@` fails. |
| `url` | The value must be a URL. No parameters. | `"url"` | `https://garage.be` passes, `garage` fails. |
| `numeric` | Only digits. No parameters. | `"numeric"` | `12345` passes, `12a45` fails. |
| `alpha`, `alpha_num`, `alpha_dash`, `alpha_spaces` | Only letters; `alpha_num` also allows digits, `alpha_dash` digits, dashes and underscores, `alpha_spaces` spaces. No parameters. | `"alpha_num"` | `ABC123` passes, `ABC-123` fails. |
| `regex` | The value must match a pattern. Parameter: `/pattern/flags`; the `g` and `y` flags are dropped. | `"regex:/^[0-9]{4}$/i"` | Exactly four digits. |
| `between` | A number within a range, bounds included. Parameters: `min,max`. | `"between:-180,180"` | A longitude. |
| `min`, `max` | A minimum or maximum number of characters. Parameter: the length. | `"max:500"` | At most 500 characters. |
| `min_value`, `max_value` | A minimum or maximum number. Parameter: the number. | `"min_value:0"` | No negative price. |
| `max_date_today` | A date that is not in the future. No parameters. | `"max_date_today"` | A first registration date up to today. |
| `existing_date` | A date that exists on the calendar. No parameters. | `"existing_date"` | `31/02/2026` fails. |
| `has_required_relation` | The entity needs relations of one type. Parameters: `amount:relationType:exact`; `exact` is `true` for exactly `amount`, `false` for at least `amount`. | `"has_required_relation:1:for_car:true"` | A work order is for exactly one car. |
| `has_min_max_amount_of_relations` | The number of relations of one type stays within a range. Parameters: `relationType:min:max`. | `"has_min_max_amount_of_relations:uses_part:0:10"` | A work order uses at most 10 parts. |
| `has_one_of_required_relations` | The entity needs relations among several types together. Parameters: `amount:relationType:relationType:…`. | `"has_one_of_required_relations:1:owns:owned_by"` | At least one `owns` or `owned_by` relation. |
| `has_one_of_required_metadata` | Some of several metadata fields must be filled. Parameters: `amount:key:key:…`. | `"has_one_of_required_metadata:1:phone:email"` | A customer has a phone number or an email address. |
| `no_defaults` | Turns off the `no_xss` check every field gets by default. `no_xss` rejects HTML that the sanitizer would change, such as a `<script>` tag. No parameters. | `"no_defaults"` | A value with a `<script>` tag is no longer rejected. |

The other vee-validate rules (`digits`, `length`, `one_of`, `size`, ...) work
the same way. The GraphQL service rejects a query that uses an unknown rule
name, so a typo shows up as an error instead of a check that silently never
runs.

`fastValidationMessage` is the translation key of the message shown while the
value fails a rule. Without it, the PWA shows the rule's default message.

## Forms

A field receives its rules only when its input field selects `validation`:

```graphql
customer: metaData {
  key(input: "email")
  inputField(type: baseTextField) {
    ...inputfield
    validation {
      ...validation
    }
  }
}
```

The `...inputfield` fragment does not select `validation` itself, so a field
without the selection gets no rules, registry or not.

**Edit forms** know the entity type from the entity being edited, so nothing
else is needed.

**Create forms** have no entity yet. Pass the type to `GetDynamicForm`:

```graphql
query GetCarCreateForm {
  GetDynamicForm(entityType: "car") {
    label(input: "navigation.create-car")
    car: formTab {
      formFields {
        licence_plate: metaData {
          key(input: "licence_plate")
          inputField(type: baseTextField) {
            ...inputfield
            validation {
              ...validation
            }
          }
        }
        # ...
      }
    }
  }
}
```

Leave `entityType` out of forms that create several types at once, or whose
fields do not belong to one entity type, such as an import or upload form.

On a create form, the relation rules (`has_required_relation`,
`has_one_of_required_relations`) act as `required`: the relation is made after
the entity exists, so the form checks that a value was picked.

### Rules on a single field

A query can still pass rules to one field:

```graphql
validation(input: { value: ["required", "max:500"] }) {
  ...validation
}
```

The query's rules and the registry's are combined, one rule per name:

- A rule only the registry has is added.
- A rule both have takes the query's parameters: `"max:200"` in the query
  overrides `"max:500"` in the registry.
- The query's `fastValidationMessage` wins over the registry's.
- `validation(input: { value: [] })` drops the registry rules for that field,
  for example on a search form where a required field may stay empty.

::: tip Keep entity rules in the registry.
A rule that belongs to the entity type, such as "a work order always has a
title", goes in the registry. A query rule repeats it in every form, and the
copies drift apart.
:::

## Filters

A filter on a required field has no use for "has a value" and "has no value":
every entity has a value. The GraphQL service leaves those two matchers out of a
filter's `allowedMatchers` when all of these hold:

- The filter is loaded through `EntityTypeFilters(type:)`, so its entity type is
  known.
- Every key of the filter maps to a field that is `required` in the registry.
- The filter sets no `allowedMatchers` of its own. Explicit `allowedMatchers`
  always win.
- The filter's `defaultMatcher` is not "has a value" or "has no value".

The filter key is mapped to a metadata key with the client's
`features.simpleSearch.clientKeyFormat`:

```ts
features: {
  simpleSearch: {
    simpleSearchMetadataKey: ["name"],
    clientKeyFormat: ["pim:1|properties.$metadata_key.value"],
  },
},
```

With that format, the filter key `pim:1|properties.licence_plate.value` maps to
`licence_plate`. Without a `clientKeyFormat`, the default
`elody:1|metadata.$metadata_key.value` is used.

Only `required` counts. Relation rules and format rules leave the filter
unchanged.

::: warning Required in the registry should mean required in the data.
The registry is a frontend rule. When the collection service does not require
the field too, entities created through the API or an import can still lack it,
and the filter no longer offers "has no value" to find them. Add the field to
the collection service's required properties, or give it a default there.
:::

## Where it lives

| File | Service | Role |
| --- | --- | --- |
| `helpers/validationRules.ts` | elody-base-graphql | Rule parsing, the registry lookup, merging query and registry rules, the filter check |
| `baseModule/baseResolver.ts` | elody-base-graphql | `InputField.validation`, `GetDynamicForm`, `AdvancedFilters.advancedFilter` |
| `src/components/metadata/useFieldValidation.ts` | elody-pwa | Turns the rule strings into vee-validate rules |
| `src/allowedMatchersTransform.ts` | elody-pwa | Makes every `advancedFilter` selection ask for `allowedMatchers` |
| `src/validationRules.ts` | client GraphQL service | The client's registry |
