[einvoicing](../wiki/globals) / DocumentId

# Class: DocumentId

## Extends

- `EntityId`\<`string`\>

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

`EntityId<string>.constructor`

#### Defined in

[base/EntityId.ts:17](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L17)

## Properties

### \_recordId

> `protected` **\_recordId**: `string` = `null`

#### Inherited from

`EntityId._recordId`

#### Defined in

[base/EntityId.ts:14](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L14)

***

### \_uuid

> `protected` **\_uuid**: `string` = `null`

#### Inherited from

`EntityId._uuid`

#### Defined in

[base/EntityId.ts:15](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L15)

***

### DocumentId

> `readonly` **DocumentId**: `"document_id"` = `'document_id'`

#### Defined in

[interface/IDocument.ts:23](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L23)

## Accessors

### hashOptions

#### Get Signature

> **get** **hashOptions**(): [`string`, `number`]

##### Returns

[`string`, `number`]

#### Inherited from

`EntityId.hashOptions`

#### Defined in

[base/EntityId.ts:31](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L31)

## Methods

### equals()

> **equals**(`id`): `boolean`

#### Parameters

##### id

`EntityId`\<`string`\>

#### Returns

`boolean`

#### Inherited from

`EntityId.equals`

#### Defined in

[base/EntityId.ts:65](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L65)

***

### fromHash()

> **fromHash**(`hash`): `EntityId`\<`string`\>

#### Parameters

##### hash

`string`

#### Returns

`EntityId`\<`string`\>

#### Inherited from

`EntityId.fromHash`

#### Defined in

[base/EntityId.ts:43](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L43)

***

### toHash()

> **toHash**(): `string`

#### Returns

`string`

#### Inherited from

`EntityId.toHash`

#### Defined in

[base/EntityId.ts:35](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L35)

***

### toPrimitive()

> **toPrimitive**(): `string`

#### Returns

`string`

#### Inherited from

`EntityId.toPrimitive`

#### Defined in

[base/EntityId.ts:57](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L57)

***

### toString()

> **toString**(): `string`

#### Returns

`string`

#### Inherited from

`EntityId.toString`

#### Defined in

[base/EntityId.ts:61](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/EntityId.ts#L61)
