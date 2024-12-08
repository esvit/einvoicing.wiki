[einvoicing](../wiki/globals) / Party

# Class: Party

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IParty`](../wiki/Interface.IParty)\>

## Constructors

### new Party()

> `protected` **new Party**(`props`): [`Party`](../wiki/Class.Party)

#### Parameters

##### props

[`IParty`](../wiki/Interface.IParty)

#### Returns

[`Party`](../wiki/Class.Party)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IParty`](../wiki/Interface.IParty)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IParty`](../wiki/Interface.IParty)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IParty`](../wiki/Interface.IParty)

#### Returns

[`IParty`](../wiki/Interface.IParty)

#### Defined in

[valueObject/Party.ts:32](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Party.ts#L32)

***

### create()

> `static` **create**(`props`): [`Party`](../wiki/Class.Party)

#### Parameters

##### props

[`IParty`](../wiki/Interface.IParty)

#### Returns

[`Party`](../wiki/Class.Party)

#### Defined in

[valueObject/Party.ts:28](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/Party.ts#L28)
