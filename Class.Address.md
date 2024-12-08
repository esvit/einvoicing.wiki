[einvoicing](../wiki/globals) / Address

# Class: Address

## Extends

- `ValueObject`\<[`IAddress`](../wiki/Interface.IAddress)\>

## Constructors

### new Address()

> `protected` **new Address**(`props`): [`Address`](../wiki/Class.Address)

#### Parameters

##### props

[`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`Address`](../wiki/Class.Address)

#### Inherited from

`ValueObject<IAddress>.constructor`

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAddress`](../wiki/Interface.IAddress)

#### Inherited from

`ValueObject.props`

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

`ValueObject`\<[`IAddress`](../wiki/Interface.IAddress)\>

#### Returns

`boolean`

#### Inherited from

`ValueObject.equals`

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`IAddress`](../wiki/Interface.IAddress)

#### Defined in

[valueObject/Address.ts:26](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/Address.ts#L26)

***

### create()

> `static` **create**(`props`): [`Address`](../wiki/Class.Address)

#### Parameters

##### props

[`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`Address`](../wiki/Class.Address)

#### Defined in

[valueObject/Address.ts:22](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/Address.ts#L22)
