[einvoicing](../wiki/globals) / DocumentLineId

# Class: DocumentLineId

## Extends

- [`EntityId`](../wiki/Class.EntityId)\<`string`\>

## Constructors

### new DocumentLineId()

> **new DocumentLineId**(`recordId`, `isHash`, `uuid`): [`DocumentLineId`](../wiki/Class.DocumentLineId)

#### Parameters

##### recordId

`string` = `null`

##### isHash

`boolean` = `false`

##### uuid

`string` = `null`

#### Returns

[`DocumentLineId`](../wiki/Class.DocumentLineId)

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`constructor`](../wiki/Class.EntityId#constructors)

#### Defined in

[base/EntityId.ts:17](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L17)

## Properties

### \_recordId

> `protected` **\_recordId**: `string` = `null`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`_recordId`](../wiki/Class.EntityId#_recordid)

#### Defined in

[base/EntityId.ts:14](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L14)

***

### \_uuid

> `protected` **\_uuid**: `string` = `null`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`_uuid`](../wiki/Class.EntityId#_uuid)

#### Defined in

[base/EntityId.ts:15](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L15)

***

### DocumentLineId

> `readonly` **DocumentLineId**: `"document_line_id"` = `'document_line_id'`

#### Defined in

[interface/IDocumentLine.ts:16](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/interface/IDocumentLine.ts#L16)

## Accessors

### hashOptions

#### Get Signature

> **get** **hashOptions**(): [`string`, `number`]

##### Returns

[`string`, `number`]

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`hashOptions`](../wiki/Class.EntityId#hashoptions)

#### Defined in

[base/EntityId.ts:31](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L31)

## Methods

### equals()

> **equals**(`id`): `boolean`

#### Parameters

##### id

[`EntityId`](../wiki/Class.EntityId)\<`string`\>

#### Returns

`boolean`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`equals`](../wiki/Class.EntityId#equals)

#### Defined in

[base/EntityId.ts:65](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L65)

***

### fromHash()

> **fromHash**(`hash`): [`EntityId`](../wiki/Class.EntityId)\<`string`\>

#### Parameters

##### hash

`string`

#### Returns

[`EntityId`](../wiki/Class.EntityId)\<`string`\>

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`fromHash`](../wiki/Class.EntityId#fromhash)

#### Defined in

[base/EntityId.ts:43](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L43)

***

### toHash()

> **toHash**(): `string`

#### Returns

`string`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`toHash`](../wiki/Class.EntityId#tohash)

#### Defined in

[base/EntityId.ts:35](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L35)

***

### toPrimitive()

> **toPrimitive**(): `string`

#### Returns

`string`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`toPrimitive`](../wiki/Class.EntityId#toprimitive)

#### Defined in

[base/EntityId.ts:57](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L57)

***

### toString()

> **toString**(): `string`

#### Returns

`string`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`toString`](../wiki/Class.EntityId#tostring)

#### Defined in

[base/EntityId.ts:61](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/EntityId.ts#L61)
