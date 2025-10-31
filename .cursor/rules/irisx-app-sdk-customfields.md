# CustomFields Rule for Trackunit IrisX App SDK

## Overview

**CustomFields are the primary mechanism for storing data from IrisX applications.** They allow IrisX App developers to extend the Trackunit data model by storing additional information on entities like assets, accounts, groups, and sites.

### Key Use Cases:

- **Extending the data model**: Add new fields and attributes to existing Trackunit entities
- **Storing user input**: Capture and persist form data, user preferences, and settings
- **Storing metadata**: Keep application-specific information, configuration data, and operational metrics
- **Fleet-specific data**: Custom attributes unique to specific fleet management needs
- **Performance metrics**: Custom KPIs and measurement data not available in standard Trackunit data
- **Business logic data**: Information required for app-specific workflows and processes

**Important**: CustomFields are the recommended and supported way to persist any data your IrisX app needs to store. Do not attempt to use external databases or storage solutions - use CustomFields for all persistent data requirements.

## 1. Defining Custom Fields

### Manifest Configuration

Custom fields must be defined in your IrisX App manifest using the `customFieldDefinitions` array:

```typescript
// In your app manifest
customFieldDefinitions: [
  {
    type: 'STRING',
    entityType: 'ASSET',
    key: 'myCustomField',
    translations: [
      {
        language: 'en',
        title: 'My Custom Field',
        description: 'Description of what this field stores',
      },
    ],
    uiEditable: true,
    uiVisible: true,
    scopeType: ScopeType.ACCOUNT,
  },
];
```

### Required Properties

- **`type`**: Field data type (see supported types below)
- **`entityType`**: Entity the field applies to (`ACCOUNT`, `ASSET`, `GROUP`, `SITE`)
- **`key`**: Programmatic identifier (cannot be changed after creation)
- **`translations`**: UI labels and descriptions for each supported language
- **`scopeType`**: Data access scope (see scope types below)

### Optional Properties

- **`uiEditable`**: Whether field can be edited in Manager UI (default: true)
- **`uiVisible`**: Whether field is visible in Manager UI (default: true)

## 2. Supported Field Types

| Type           | Description                       | Extra Properties                                        |
| -------------- | --------------------------------- | ------------------------------------------------------- |
| `BOOLEAN`      | True/false values                 | -                                                       |
| `DATE`         | ISO8601 formatted dates           | -                                                       |
| `DROPDOWN`     | Predefined option lists           | `allValues`, `multiSelect`, `dropDownValueReplacements` |
| `EMAIL`        | Email addresses with mailto links | -                                                       |
| `NUMBER`       | Numeric values                    | `minimum`, `maximum`, `isInteger`, `unitSi`, `unitUs`   |
| `PHONE_NUMBER` | E.164 formatted phone numbers     | -                                                       |
| `STRING`       | Free text                         | `minimumLength`, `maximumLength`, `pattern`             |
| `WEB_ADDRESS`  | URLs as clickable links           | -                                                       |
| `JSON`         | JSON objects                      | -                                                       |
| `MONETARY`     | Currency values (ISO 4217)        | `minimum`, `maximum`, `currency`                        |

### Example Field Definitions

```typescript
// String field with validation
{
  type: 'STRING',
  entityType: 'ASSET',
  key: 'serialNumber',
  translations: [{ language: 'en', title: 'Serial Number', description: 'Asset serial number' }],
  minimumLength: 5,
  maximumLength: 20,
  pattern: '^[A-Z0-9]+$'
}

// Number field with units
{
  type: 'NUMBER',
  entityType: 'ASSET',
  key: 'fuelCapacity',
  translations: [{ language: 'en', title: 'Fuel Capacity', description: 'Tank capacity' }],
  minimum: 0,
  maximum: 1000,
  unitSi: 'L',
  unitUs: 'gal'
}

// Dropdown with multiple selection
{
  type: 'DROPDOWN',
  entityType: 'ASSET',
  key: 'features',
  translations: [{ language: 'en', title: 'Features', description: 'Available features' }],
  allValues: ['GPS', 'Camera', 'Bluetooth', 'WiFi'],
  multiSelect: true
}
```

## 3. Scope Types

| Scope                       | Description                                           |
| --------------------------- | ----------------------------------------------------- |
| `ACCOUNT`                   | Values shared within a single account only            |
| `ACCOUNT_WRITE_GLOBAL_READ` | Account can write, all accounts can read              |
| `GLOBAL`                    | Values shared between all accounts with entity access |

## 4. Using Custom Fields in React Components

### Required Hooks

Use these hooks to interact with custom fields:

```typescript
import { useCustomFieldsValueAndDefinition, useUpdateCustomFieldValues, useCurrentUserSystemOfMeasurement } from '@trackunit/react-core-contexts-host';
```

### Basic Implementation Pattern

```typescript
import React from 'react';
import { useForm } from 'react-hook-form';
import { Card, CardBody, CardHeader, CardFooter, Button, Spinner } from '@trackunit/react-components';
import { CustomField } from '@trackunit/react-core-contexts-host';

const CustomFieldsForm = ({ assetId }: { assetId: string }) => {
  const { register, handleSubmit, formState, setValue, control } = useForm({
    shouldUnregister: false,
  });

  const { systemOfMeasurement } = useCurrentUserSystemOfMeasurement();

  const { fields, loading } = useCustomFieldsValueAndDefinition({
    entityType: 'ASSET',
    entityId: assetId,
    systemOfMeasurement: systemOfMeasurement ?? 'SI',
  });

  const { updateCustomFields, inProgress } = useUpdateCustomFieldValues(assetId, 'ASSET', fields, systemOfMeasurement ?? 'SI');

  if (loading) {
    return <Spinner />;
  }

  return (
    <Card>
      <CardHeader heading="Custom Fields" />
      <CardBody>
        {fields.map((field) => {
          const isEditable = field.valueEditable && (field.definition.uiEditable ?? true);
          return <CustomField key={field.definition.key} control={control} field={field} formState={formState} isEditable={isEditable} register={register} setValue={setValue} unitPreference={systemOfMeasurement} />;
        })}
      </CardBody>
      <CardFooter>
        <Button loading={inProgress} onClick={handleSubmit(updateCustomFields)}>
          {inProgress ? 'Saving...' : 'Save Changes'}
        </Button>
      </CardFooter>
    </Card>
  );
};
```

## 5. Best Practices

### Field Design

- **Use descriptive keys**: Choose clear, descriptive field keys that won't need changing
- **Add proper translations**: Always provide meaningful titles and descriptions
- **Set appropriate constraints**: Use min/max values, length limits, and patterns for validation
- **Consider data types**: Choose the most appropriate type for your data

### Performance

- **Batch updates**: Use `useUpdateCustomFieldValues` to update multiple fields at once
- **Handle loading states**: Always show loading indicators while fetching data
- **Error handling**: Implement proper error handling for failed updates

### Data Management

- **Plan for migration**: Consider existing data when changing field definitions
- **Use appropriate scopes**: Choose the right scope type for your data sharing needs
- **Validate user input**: Implement client-side validation matching your field constraints

## 6. Common Use Cases

### Fleet Management

```typescript
// Store vehicle-specific information
{
  type: 'NUMBER',
  entityType: 'ASSET',
  key: 'fuelEfficiency',
  translations: [{ language: 'en', title: 'Fuel Efficiency', description: 'Miles per gallon' }],
  unitSi: 'L/100km',
  unitUs: 'mpg'
}
```

### Asset Utilization

```typescript
// Track custom performance metrics
{
  type: 'JSON',
  entityType: 'ASSET',
  key: 'performanceMetrics',
  translations: [{ language: 'en', title: 'Performance Data', description: 'Custom metrics' }]
}
```

### Driver Safety

```typescript
// Store safety-related information
{
  type: 'DROPDOWN',
  entityType: 'ASSET',
  key: 'safetyRating',
  translations: [{ language: 'en', title: 'Safety Rating', description: 'Driver safety score' }],
  allValues: ['Excellent', 'Good', 'Fair', 'Poor']
}
```

## 7. Local Development

- Custom fields are available immediately in local development
- Changes to field definitions require app redeployment
- Test with various data types and edge cases
- Verify validation rules work as expected

## 8. Deployment Considerations

- **Field keys are immutable**: Cannot be changed after creation
- **Definition updates**: Changing field definitions affects all existing data
- **Migration planning**: Consider data migration when modifying existing fields
- **Approval process**: Custom field changes require app approval and marketplace submission

## 9. Error Handling

```typescript
const CustomFieldsComponent = () => {
  const { fields, loading, error } = useCustomFieldsValueAndDefinition({
    entityType: 'ASSET',
    entityId: assetId,
    systemOfMeasurement: systemOfMeasurement ?? 'SI',
  });

  if (loading) return <Spinner />;
  if (error) return <ErrorState message="Failed to load custom fields" />;

  // Render fields...
};
```

## 10. Integration with Trackunit Components

Always use the provided `CustomField` component for consistent UI:

```typescript
import { CustomField } from '@trackunit/react-core-contexts-host';

// This handles all field types automatically
<CustomField control={control} field={field} formState={formState} isEditable={isEditable} register={register} setValue={setValue} unitPreference={systemOfMeasurement} />;
```

## References

- [Save Data from Your App](https://developers.trackunit.com/docs/save-data-from-your-app)
- [Defining a Custom Field](https://developers.trackunit.com/docs/defining-a-custom-field)
- [Using a Custom Field](https://developers.trackunit.com/docs/using-a-custom-field)
- [Local Development](https://developers.trackunit.com/docs/local-development)
- [Deploying a New Custom Field](https://developers.trackunit.com/docs/deploying-a-new-custom-field)
