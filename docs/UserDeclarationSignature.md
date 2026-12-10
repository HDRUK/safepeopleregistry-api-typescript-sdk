# UserDeclarationSignature


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | A User\&#39;s signature of one version of a Custodian\&#39;s declaration.  Everything except the reminder timestamps is covered by the seal, and the model refuses to change sealed fields once written. | [optional] [default to undefined]
**custodian_id** | **number** |  | [optional] [default to undefined]
**registry_id** | **number** |  | [optional] [default to undefined]
**method** | **string** |  | [optional] [default to undefined]
**signed_name** | **string** |  | [optional] [default to undefined]
**signed_at** | **string** |  | [optional] [default to undefined]
**expires_at** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**version** | [**CustodianDeclarationVersion**](CustodianDeclarationVersion.md) |  | [optional] [default to undefined]
**file** | [**CustodianDeclarationVersionFile**](CustodianDeclarationVersionFile.md) |  | [optional] [default to undefined]

## Example

```typescript
import { UserDeclarationSignature } from '@hdruk/safepeopleregistry-api-sdk';

const instance: UserDeclarationSignature = {
    id,
    custodian_id,
    registry_id,
    method,
    signed_name,
    signed_at,
    expires_at,
    status,
    version,
    file,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
