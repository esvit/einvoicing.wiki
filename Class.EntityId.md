[einvoicing](../wiki/globals) / EntityId

# Class: EntityId\<T\>

## Extended by

- [`DocumentId`](../wiki/Class.DocumentId)
- [`DocumentLineId`](../wiki/Class.DocumentLineId)
- [`TaxId`](../wiki/Class.TaxId)

## Type Parameters

• **T**

## Constructors

### new EntityId()

> **new EntityId**\<`T`\>(`recordId`, `isHash`, `uuid`): [`EntityId`](../wiki/Class.EntityId)\<`T`\>

#### Parameters

##### recordId

`T` = `null`

##### isHash

`boolean` = `false`

##### uuid

`string` = `null`

#### Returns

[`EntityId`](../wiki/Class.EntityId)\<`T`\>

#### Defined in

[base/EntityId.ts:17](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L17)

## Properties

### \_recordId

> `protected` **\_recordId**: `T` = `null`

#### Defined in

[base/EntityId.ts:14](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L14)

***

### \_uuid

> `protected` **\_uuid**: `string` = `null`

#### Defined in

[base/EntityId.ts:15](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L15)

## Accessors

### hashOptions

#### Get Signature

> **get** **hashOptions**(): [`string`, `number`]

##### Returns

[`string`, `number`]

#### Defined in

[base/EntityId.ts:31](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L31)

## Methods

### equals()

> **equals**(`id`): `boolean`

#### Parameters

##### id

[`EntityId`](../wiki/Class.EntityId)\<`T`\>

#### Returns

`boolean`

#### Defined in

[base/EntityId.ts:65](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L65)

***

### fromHash()

> **fromHash**(`hash`): [`EntityId`](../wiki/Class.EntityId)\<`T`\>

#### Parameters

##### hash

`string`

#### Returns

[`EntityId`](../wiki/Class.EntityId)\<`T`\>

#### Defined in

[base/EntityId.ts:43](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L43)

***

### toHash()

> **toHash**(): `string`

#### Returns

`string`

#### Defined in

[base/EntityId.ts:35](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L35)

***

### toPrimitive()

> **toPrimitive**(): `T`

#### Returns

`T`

#### Defined in

[base/EntityId.ts:57](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L57)

***

### toString()

> **toString**(): `string`

#### Returns

`string`

#### Defined in

[base/EntityId.ts:61](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/EntityId.ts#L61)
