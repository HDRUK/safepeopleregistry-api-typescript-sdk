# CustodianDeclaration

A Custodian\'s User declaration settings and its current version

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** |  | [optional] [default to undefined]
**custodian_id** | **number** |  | [optional] [default to undefined]
**validity_months** | **number** | null &#x3D; indefinite | [optional] [default to undefined]
**requires_manual_check** | **boolean** |  | [optional] [default to undefined]
**current_version** | [**CustodianDeclarationVersion**](CustodianDeclarationVersion.md) |  | [optional] [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CustodianDeclaration } from '@hdruk/safepeopleregistry-api-sdk';

const instance: CustodianDeclaration = {
    id,
    custodian_id,
    validity_months,
    requires_manual_check,
    current_version,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
