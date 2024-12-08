[einvoicing](../wiki/globals) / Address

# Class: Address

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IAddress`](../wiki/Interface.IAddress)\>

## Constructors

### new Address()

> `protected` **new Address**(`props`): [`Address`](../wiki/Class.Address)

#### Parameters

##### props

[`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`Address`](../wiki/Class.Address)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAddress`](../wiki/Interface.IAddress)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IAddress`](../wiki/Interface.IAddress)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`IAddress`](../wiki/Interface.IAddress)

#### Defined in

[valueObject/Address.ts:26](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Address.ts#L26)

***

### create()

> `static` **create**(`props`): [`Address`](../wiki/Class.Address)

#### Parameters

##### props

[`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`Address`](../wiki/Class.Address)

#### Defined in

[valueObject/Address.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Address.ts#L22)
