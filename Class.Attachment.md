[einvoicing](../wiki/globals) / Attachment

# Class: Attachment

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IAttachment`](../wiki/Interface.IAttachment)\>

## Implements

- [`IAttachment`](../wiki/Interface.IAttachment)

## Constructors

### new Attachment()

> `protected` **new Attachment**(`props`): [`Attachment`](../wiki/Class.Attachment)

#### Parameters

##### props

[`IAttachment`](../wiki/Interface.IAttachment)

#### Returns

[`Attachment`](../wiki/Class.Attachment)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAttachment`](../wiki/Interface.IAttachment)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/ValueObject.ts#L16)

## Accessors

### content

#### Get Signature

> **get** **content**(): [`BinaryObject`](../wiki/Class.BinaryObject)

Get the content.

##### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Set Signature

> **set** **content**(`value`): `void`

Set the content.

##### Parameters

###### value

[`BinaryObject`](../wiki/Class.BinaryObject)

##### Returns

`void`

#### Implementation of

[`IAttachment`](../wiki/Interface.IAttachment).[`content`](../wiki/Interface.IAttachment#content)

#### Defined in

[valueObject/Attachment.ts:87](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/valueObject/Attachment.ts#L87)

***

### description

#### Get Signature

> **get** **description**(): `string`

Get the attachment description.

##### Returns

`string`

#### Set Signature

> **set** **description**(`value`): `void`

Set the attachment description.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Implementation of

[`IAttachment`](../wiki/Interface.IAttachment).[`description`](../wiki/Interface.IAttachment#description)

#### Defined in

[valueObject/Attachment.ts:59](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/valueObject/Attachment.ts#L59)

***

### documentTypeCode

#### Get Signature

> **get** **documentTypeCode**(): `number`

Get the document type code.

##### Returns

`number`

#### Set Signature

> **set** **documentTypeCode**(`value`): `void`

Set the document type code.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Implementation of

[`IAttachment`](../wiki/Interface.IAttachment).[`documentTypeCode`](../wiki/Interface.IAttachment#documenttypecode)

#### Defined in

[valueObject/Attachment.ts:45](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/valueObject/Attachment.ts#L45)

***

### externalUri

#### Get Signature

> **get** **externalUri**(): `string`

Get the external URI.

##### Returns

`string`

#### Set Signature

> **set** **externalUri**(`value`): `void`

Set the external URI.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Implementation of

[`IAttachment`](../wiki/Interface.IAttachment).[`externalUri`](../wiki/Interface.IAttachment#externaluri)

#### Defined in

[valueObject/Attachment.ts:73](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/valueObject/Attachment.ts#L73)

***

### id

#### Get Signature

> **get** **id**(): [`Identifier`](../wiki/Class.Identifier)

Get the attachment ID.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **id**(`value`): `void`

Set the attachment ID.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Implementation of

[`IAttachment`](../wiki/Interface.IAttachment).[`id`](../wiki/Interface.IAttachment#id)

#### Defined in

[valueObject/Attachment.ts:31](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/valueObject/Attachment.ts#L31)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IAttachment`](../wiki/Interface.IAttachment)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAttachment`](../wiki/Interface.IAttachment)

#### Returns

[`IAttachment`](../wiki/Interface.IAttachment)

#### Defined in

[valueObject/Attachment.ts:98](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/valueObject/Attachment.ts#L98)

***

### create()

> `static` **create**(`ref`): [`Attachment`](../wiki/Class.Attachment)

#### Parameters

##### ref

[`IAttachment`](../wiki/Interface.IAttachment)

#### Returns

[`Attachment`](../wiki/Class.Attachment)

#### Defined in

[valueObject/Attachment.ts:24](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/valueObject/Attachment.ts#L24)
