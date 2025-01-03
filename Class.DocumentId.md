[einvoicing](../wiki/globals) / DocumentId

# Class: DocumentId

## Extends

- [`EntityId`](../wiki/Class.EntityId)\<`string`\>

## Constructors

### new DocumentId()

> **new DocumentId**(`recordId`, `isHash`, `uuid`): [`DocumentId`](../wiki/Class.DocumentId)

#### Parameters

##### recordId

`string` = `null`

##### isHash

`boolean` = `false`

##### uuid

`string` = `null`

#### Returns

[`DocumentId`](../wiki/Class.DocumentId)

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`constructor`](../wiki/Class.EntityId#constructors)

#### Defined in

[base/EntityId.ts:17](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L17)

## Properties

### \_recordId

> `protected` **\_recordId**: `string` = `null`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`_recordId`](../wiki/Class.EntityId#_recordid)

#### Defined in

[base/EntityId.ts:14](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L14)

***

### \_uuid

> `protected` **\_uuid**: `string` = `null`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`_uuid`](../wiki/Class.EntityId#_uuid)

#### Defined in

[base/EntityId.ts:15](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L15)

***

### DocumentId

> `readonly` **DocumentId**: `"document_id"` = `'document_id'`

#### Defined in

[interface/IDocument.ts:24](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/interface/IDocument.ts#L24)

## Accessors

### hashOptions

#### Get Signature

> **get** **hashOptions**(): [`string`, `number`]

##### Returns

[`string`, `number`]

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`hashOptions`](../wiki/Class.EntityId#hashoptions)

#### Defined in

[base/EntityId.ts:34](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L34)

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

[base/EntityId.ts:70](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L70)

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

[base/EntityId.ts:46](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L46)

***

### toHash()

> **toHash**(): `string`

#### Returns

`string`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`toHash`](../wiki/Class.EntityId#tohash)

#### Defined in

[base/EntityId.ts:38](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L38)

***

### toPrimitive()

> **toPrimitive**(): `string`

#### Returns

`string`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`toPrimitive`](../wiki/Class.EntityId#toprimitive)

#### Defined in

[base/EntityId.ts:62](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L62)

***

### toString()

> **toString**(): `string`

#### Returns

`string`

#### Inherited from

[`EntityId`](../wiki/Class.EntityId).[`toString`](../wiki/Class.EntityId#tostring)

#### Defined in

[base/EntityId.ts:66](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/EntityId.ts#L66)
