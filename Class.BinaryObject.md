[einvoicing](../wiki/globals) / BinaryObject

# Class: BinaryObject

## Extends

- `ValueObject`\<[`IBinaryObject`](../wiki/Interface.IBinaryObject)\>

## Constructors

### new BinaryObject()

> `protected` **new BinaryObject**(`props`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### props

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Inherited from

`ValueObject<IBinaryObject>.constructor`

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Inherited from

`ValueObject.props`

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

`ValueObject`\<[`IBinaryObject`](../wiki/Interface.IBinaryObject)\>

#### Returns

`boolean`

#### Inherited from

`ValueObject.equals`

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:30](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/BinaryObject.ts#L30)

***

### create()

> `static` **create**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/BinaryObject.ts#L18)

***

### createFromBase64()

> `static` **createFromBase64**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

`Omit`\<[`IBinaryObject`](../wiki/Interface.IBinaryObject), `"content"`\> & `object`

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:22](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/BinaryObject.ts#L22)
