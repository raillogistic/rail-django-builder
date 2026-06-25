# Model Forms (Dynamic Form)

The `ModelForm` component generates forms from Django model metadata. It handles validation, nested relations, field dependencies, and submission automatically.

## Basic Usage

```tsx
import { ModelForm } from "@/widgets/model-form";

<ModelForm<MyModel>
  app="myapp"
  model="MyModel"
  mode="CREATE"      // "CREATE" | "UPDATE" | "VIEW"
  objectId={id}      // required for UPDATE
  onSuccess={(result) => { /* handle success */ }}
/>
```

## Field Overrides

Customize individual field behavior via `fieldOverrides`:

```tsx
fieldOverrides={{
  myField: {
    hidden: true,                                   // remove from UI and submission
    disabled: isUpdate,                             // disable in update mode
    transform: (value) => value === "" ? undefined : value,  // clean empty values
    type: "textarea",                               // override input type
    colSpan: 2,                                     // span multiple columns
    dependsOn: ["otherField"],                      // declare dependency
    disabledWhen: (values) => Boolean(values.otherField),   // UI-level mutual exclusion
  },
}}
```

### Stripping a field from submission payload

When a field must never be sent to the server, combine three layers of defense:

```tsx
fieldOverrides={{
  endDate: {
    hidden: true,                                   // 1. strip from editable schema
    transform: (value) =>
      value === "" || value === null ? undefined : value,  // 2. safety net
  },
}}
runtimeOverrides={[
  { path: "endDate", action: "UNSET" },             // 3. unconditional removal at submission
]}
```

Layer 3 (`runtimeOverrides` with `UNSET`) is the most reliable — it runs inside `buildSubmissionValues`, the final assembly step before the GraphQL mutation is built.

## Form-Level Cross-Field Validation

Use `behavior.validate` for rules spanning multiple fields (e.g., at-least-one-of, mutual exclusion):

```tsx
behavior={{
  validate: (values: Record<string, unknown>) => {
    const errors: Record<string, string> = {};
    const hasEmployee = Boolean(values.assignedToEmployee);
    const hasService = Boolean(values.assignedToService);

    if (!hasEmployee && !hasService) {
      errors.assignedToEmployee = "Un employé ou un service est requis.";
      errors.assignedToService = "Un employé ou un service est requis.";
    }

    return errors;
  },
}}
```

The `validate` function merges with generated validators from the contract. Return an object keyed by field path with error messages.

## Generated Sections

Organize fields into sections with custom titles and column layouts:

```tsx
generatedSections={[
  {
    id: "main",
    title: "Informations Principales",
    columns: 2,
    fields: ["name", "reference", "category"],
  },
  {
    id: "details",
    title: "Détails",
    columns: 1,
    fields: ["description"],
  },
]}
```

## Nested Relations

Render and edit related models inline via `nested`:

```tsx
nested={{
  documents: {
    title: "Pièces Jointes",
    itemLabel: "Document",
    columns: 1,
  },
}}
```

## Runtime Overrides

Inject or remove values at submission time:

```tsx
runtimeOverrides={[
  { path: "organization", value: currentOrg.id, action: "REPLACE" },  // inject tenant
  { path: "internalNotes", action: "UNSET" },                          // strip field
]}
```

# Model Details (Dynamic Detail)

The `ModelDynamicDetail` component is a declarative engine for rendering a model's detail view in the Patrimoin frontend. It leverages Rail Django metadata to automatically handle permissions, field labels, data types, relationships, and actions.

## Basic Usage

The simplest way to render a model detail is to provide the `app`, `model`, and `id`.

```tsx
import { ModelDynamicDetail } from "@/widgets/model-details";

export default function AssetDetailPage({ id }: { id: string }) {
  return (
    <ModelDynamicDetail
      app="inventory"
      model="Asset"
      id={id}
    />
  );
}
```

## Layout Configuration

You can customize the layout using the `baseDetail.layout` property. If no layout is provided, it automatically renders all readable fields in a "Details" section.

### Sections and Fields

Fields can be organized into sections. Each section can have its own title, description, and column layout.

```tsx
<ModelDynamicDetail
  app="inventory"
  model="Asset"
  id={id}
  baseDetail={{
    layout: {
      sections: [
        {
          id: "general",
          title: "Informations Générales",
          columns: 2, // Number of columns in the grid
          fields: ["reference", "name", "category", "status"],
        },
        {
          id: "description",
          title: "Description",
          fields: [
            { path: "description", colSpan: 2 } // Span multiple columns
          ],
        }
      ]
    }
  }}
/>
```

### Customizing Field Rendering

You can override how specific fields are rendered using `fieldOverrides` or the `render` function in a field config.

```tsx
baseDetail={{
  layout: {
    fieldOverrides: {
      status: {
        render: ({ value }) => <Badge>{String(value)}</Badge>
      }
    }
  }
}}
```

## Tabs

Tabs allow you to organize complex models into multiple views. Sections can be assigned to a specific tab using `tabId`.

```tsx
baseDetail={{
  layout: {
    tabs: [
      { id: "main", title: "Général" },
      { id: "technical", title: "Technique" },
      { id: "history", title: "Historique" },
    ],
    sections: [
      { id: "info", tabId: "main", fields: ["name", "reference"] },
      { id: "specs", tabId: "technical", fields: ["serialNumber", "model"] },
    ]
  }
}}
```

## Nested Relationships

`ModelDynamicDetail` can automatically render related models (One-to-Many, Many-to-Many, or Foreign Keys) using the `nestedFields` configuration.

- **Table Mode**: Renders a list of related records in a table (default for to-many).
- **Object Mode**: Renders a single related record as a detail section.

```tsx
baseDetail={{
  nestedFields: {
    maintenance_logs: {
      tabId: "history",
      title: "Logs de Maintenance",
      mode: "table", // Render as a ModelTable
      fields: ["date", "description", "performedBy"],
    },
    current_assignment: {
      tabId: "main",
      title: "Affectation Actuelle",
      mode: "object", // Render as a detail section
      fields: ["user", "assignedAt"],
    }
  }
}}
```

## Actions and Mutations

The component handles standard CRUD actions and Rail Django custom mutations automatically.

### CRUD Actions

You can customize update and delete behavior via the `actions` property.

```tsx
baseDetail={{
  actions: {
    showUpdate: true,
    showDelete: true,
    navigateBack: () => window.history.back(),
    updateForm: {
      modelFormProps: {
        // Customize the update form (sections, overrides, etc.)
        layout: { variant: "popup" }
      }
    }
  }
}}
```

### Custom Mutations & Templates

Rail Django `@mutation` methods and templates are automatically discovered and rendered in dropdown menus if they are available for the current user and record state.

## Custom Sections

If you need to render arbitrary React content that isn't bound to simple fields, use `customSections`.

```tsx
baseDetail={{
  layout: {
    customSections: [
      {
        id: "custom-viz",
        title: "Visualisation",
        render: ({ data }) => (
          <MyCustomChart data={data.someMetrics} />
        )
      }
    ]
  }
}}
```

## Advanced: DynamicDetail Engine

The `DynamicDetail` component (imported from `@/widgets/model-details/DynamicDetail`) is the low-level engine used by `ModelDynamicDetail`. It is completely declarative and takes a `DetailsPageSchema`.

Use `DynamicDetail` directly if:
1. You are building a page that does **not** correspond to a single Django model.
2. You need manual control over data fetching (via `entityLoader`).
3. You want to implement a highly bespoke detail view that doesn't fit the `ModelDynamicDetail` metadata pattern.
