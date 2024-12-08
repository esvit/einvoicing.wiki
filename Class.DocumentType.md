[einvoicing](../wiki/globals) / DocumentType

# Class: DocumentType

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<\{ `type`: `number`; \}\>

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

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `object`

#### type

> **type**: `number`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/base/ValueObject.ts#L16)

## Accessors

### type

#### Get Signature

> **get** **type**(): `number`

Get the document type.

##### Returns

`number`

#### Set Signature

> **set** **type**(`value`): `void`

Set the document type.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[valueObject/DocumentType.ts:22](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/DocumentType.ts#L22)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<\{ `type`: `number`; \}\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): `number`

#### Returns

`number`

#### Defined in

[valueObject/DocumentType.ts:33](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/DocumentType.ts#L33)

***

### create()

> `static` **create**(`type`): [`DocumentType`](../wiki/Class.DocumentType)

#### Parameters

##### type

`string` | `number`

#### Returns

[`DocumentType`](../wiki/Class.DocumentType)

#### Defined in

[valueObject/DocumentType.ts:13](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/DocumentType.ts#L13)
