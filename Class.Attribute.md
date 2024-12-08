[einvoicing](../wiki/globals) / Attribute

# Class: Attribute

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IAttribute`](../wiki/Interface.IAttribute)\>

## Constructors

### new Attribute()

> `protected` **new Attribute**(`props`): [`Attribute`](../wiki/Class.Attribute)

#### Parameters

##### props

[`IAttribute`](../wiki/Interface.IAttribute)

#### Returns

[`Attribute`](../wiki/Class.Attribute)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAttribute`](../wiki/Interface.IAttribute)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IAttribute`](../wiki/Interface.IAttribute)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAttribute`](../wiki/Interface.IAttribute)

#### Returns

[`IAttribute`](../wiki/Interface.IAttribute)

#### Defined in

[valueObject/Attribute.ts:21](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Attribute.ts#L21)

***

### create()

> `static` **create**(`ref`): [`Attribute`](../wiki/Class.Attribute)

#### Parameters

##### ref

[`IAttribute`](../wiki/Interface.IAttribute)

#### Returns

[`Attribute`](../wiki/Class.Attribute)

#### Defined in

[valueObject/Attribute.ts:17](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Attribute.ts#L17)
