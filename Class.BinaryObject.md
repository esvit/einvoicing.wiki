[einvoicing](../wiki/globals) / BinaryObject

# Class: BinaryObject

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IBinaryObject`](../wiki/Interface.IBinaryObject)\>

## Constructors

### new BinaryObject()

> `protected` **new BinaryObject**(`props`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### props

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L16)

## Accessors

### content

#### Get Signature

> **get** **content**(): `string`

Get the content.

##### Returns

`string`

#### Set Signature

> **set** **content**(`value`): `void`

Set the content.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/BinaryObject.ts:61](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/BinaryObject.ts#L61)

***

### filename

#### Get Signature

> **get** **filename**(): `string`

Get the filename.

##### Returns

`string`

#### Set Signature

> **set** **filename**(`value`): `void`

Set the filename.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/BinaryObject.ts:47](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/BinaryObject.ts#L47)

***

### mimeCode

#### Get Signature

> **get** **mimeCode**(): `string`

Get the MIME code.

##### Returns

`string`

#### Set Signature

> **set** **mimeCode**(`value`): `void`

Set the MIME code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/BinaryObject.ts:33](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/BinaryObject.ts#L33)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IBinaryObject`](../wiki/Interface.IBinaryObject)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:72](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/BinaryObject.ts#L72)

***

### create()

> `static` **create**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:18](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/BinaryObject.ts#L18)

***

### createFromBase64()

> `static` **createFromBase64**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

`Omit`\<[`IBinaryObject`](../wiki/Interface.IBinaryObject), `"content"`\> & `object`

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:22](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/BinaryObject.ts#L22)
