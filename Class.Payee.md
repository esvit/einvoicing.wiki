[einvoicing](../wiki/globals) / Payee

# Class: Payee

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IPayee`](../wiki/Interface.IPayee)\>

## Constructors

### new Payee()

> `protected` **new Payee**(`props`): [`Payee`](../wiki/Class.Payee)

#### Parameters

##### props

[`IPayee`](../wiki/Interface.IPayee)

#### Returns

[`Payee`](../wiki/Class.Payee)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPayee`](../wiki/Interface.IPayee)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IPayee`](../wiki/Interface.IPayee)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPayee`](../wiki/Interface.IPayee)

#### Returns

[`IPayee`](../wiki/Interface.IPayee)

#### Defined in

[valueObject/Payee.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Payee.ts#L22)

***

### create()

> `static` **create**(`props`): [`Payee`](../wiki/Class.Payee)

#### Parameters

##### props

[`IPayee`](../wiki/Interface.IPayee)

#### Returns

[`Payee`](../wiki/Class.Payee)

#### Defined in

[valueObject/Payee.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Payee.ts#L18)
