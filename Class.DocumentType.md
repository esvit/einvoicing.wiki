[einvoicing](../wiki/globals) / DocumentType

# Class: DocumentType

## Extends

- `ValueObject`\<\{ `type`: `number`; \}\>

## Constructors

### new DocumentType()

> `protected` **new DocumentType**(`props`): [`DocumentType`](../wiki/Class.DocumentType)

#### Parameters

##### props

###### type

`number`

#### Returns

[`DocumentType`](../wiki/Class.DocumentType)

#### Inherited from

`ValueObject<{ type: number }>.constructor`

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `object`

#### type

> **type**: `number`

#### Inherited from

`ValueObject.props`

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

`ValueObject`\<\{ `type`: `number`; \}\>

#### Returns

`boolean`

#### Inherited from

`ValueObject.equals`

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): `number`

#### Returns

`number`

#### Defined in

[valueObject/DocumentType.ts:19](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/DocumentType.ts#L19)

***

### create()

> `static` **create**(`type`): [`DocumentType`](../wiki/Class.DocumentType)

#### Parameters

##### type

`string` | `number`

#### Returns

[`DocumentType`](../wiki/Class.DocumentType)

#### Defined in

[valueObject/DocumentType.ts:13](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/DocumentType.ts#L13)
