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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAttachment`](../wiki/Interface.IAttachment)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L16)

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

[valueObject/Attachment.ts:69](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Attachment.ts#L69)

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

[valueObject/Attachment.ts:41](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Attachment.ts#L41)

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

[valueObject/Attachment.ts:55](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Attachment.ts#L55)

***

### id

#### Get Signature

> **get** **id**(): `string`

Get the attachment ID.

##### Returns

`string`

#### Set Signature

> **set** **id**(`value`): `void`

Set the attachment ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Implementation of

[`IAttachment`](../wiki/Interface.IAttachment).[`id`](../wiki/Interface.IAttachment#id)

#### Defined in

[valueObject/Attachment.ts:27](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Attachment.ts#L27)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAttachment`](../wiki/Interface.IAttachment)

#### Returns

[`IAttachment`](../wiki/Interface.IAttachment)

#### Defined in

[valueObject/Attachment.ts:80](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Attachment.ts#L80)

***

### create()

> `static` **create**(`ref`): [`Attachment`](../wiki/Class.Attachment)

#### Parameters

##### ref

[`IAttachment`](../wiki/Interface.IAttachment)

#### Returns

[`Attachment`](../wiki/Class.Attachment)

#### Defined in

[valueObject/Attachment.ts:20](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Attachment.ts#L20)
