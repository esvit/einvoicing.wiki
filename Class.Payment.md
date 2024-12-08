[einvoicing](../wiki/globals) / Payment

# Class: Payment

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IPayment`](../wiki/Interface.IPayment)\>

## Constructors

### new Payment()

> `protected` **new Payment**(`props`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### props

[`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPayment`](../wiki/Interface.IPayment)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IPayment`](../wiki/Interface.IPayment)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`IPayment`](../wiki/Interface.IPayment)

#### Defined in

[valueObject/Payment.ts:42](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Payment.ts#L42)

***

### create()

> `static` **create**(`props`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### props

[`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Defined in

[valueObject/Payment.ts:38](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Payment.ts#L38)
