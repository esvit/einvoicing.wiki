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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L16)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:30](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/BinaryObject.ts#L30)

***

### create()

> `static` **create**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/BinaryObject.ts#L18)

***

### createFromBase64()

> `static` **createFromBase64**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

`Omit`\<[`IBinaryObject`](../wiki/Interface.IBinaryObject), `"content"`\> & `object`

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/BinaryObject.ts#L22)
