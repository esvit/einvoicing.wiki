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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IParty`](../wiki/Interface.IParty)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L16)

## Accessors

### additionalIdentifiers

#### Get Signature

> **get** **additionalIdentifiers**(): [`Identifier`](../wiki/Class.Identifier)[]

Get the additional identifiers.

##### Returns

[`Identifier`](../wiki/Class.Identifier)[]

#### Set Signature

> **set** **additionalIdentifiers**(`value`): `void`

Set the additional identifiers.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)[]

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:132](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L132)

***

### address

#### Get Signature

> **get** **address**(): [`Address`](../wiki/Class.Address)

Get the address.

##### Returns

[`Address`](../wiki/Class.Address)

#### Set Signature

> **set** **address**(`value`): `void`

Set the address.

##### Parameters

###### value

[`Address`](../wiki/Class.Address)

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:48](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L48)

***

### companyId

#### Get Signature

> **get** **companyId**(): [`Identifier`](../wiki/Class.Identifier)

Get the company ID.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **companyId**(`value`): `void`

Set the company ID.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:76](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L76)

***

### companyLegalForm

#### Get Signature

> **get** **companyLegalForm**(): `string`

Get the company legal form.

##### Returns

`string`

#### Set Signature

> **set** **companyLegalForm**(`value`): `void`

Set the company legal form.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:104](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L104)

***

### contact

#### Get Signature

> **get** **contact**(): `Contact`

Get the contact.

##### Returns

`Contact`

#### Set Signature

> **set** **contact**(`value`): `void`

Set the contact name.

##### Parameters

###### value

`Contact`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:118](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L118)

***

### endpointId

#### Get Signature

> **get** **endpointId**(): [`Identifier`](../wiki/Class.Identifier)

Get the endpoint ID.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **endpointId**(`value`): `void`

Set the endpoint ID.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:34](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L34)

***

### legalName

#### Get Signature

> **get** **legalName**(): `string`

Get the legal name.

##### Returns

`string`

#### Set Signature

> **set** **legalName**(`value`): `void`

Set the legal name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:62](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L62)

***

### taxRegistration

#### Get Signature

> **get** **taxRegistration**(): `TaxRegistration`[]

Get the tax registration.

##### Returns

`TaxRegistration`[]

#### Set Signature

> **set** **taxRegistration**(`value`): `void`

Set the tax registration.

##### Parameters

###### value

`TaxRegistration`[]

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:146](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L146)

***

### tradingName

#### Get Signature

> **get** **tradingName**(): `string`

Get the trading name.

##### Returns

`string`

#### Set Signature

> **set** **tradingName**(`value`): `void`

Set the trading name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:90](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L90)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IParty`](../wiki/Interface.IParty)

#### Returns

[`IParty`](../wiki/Interface.IParty)

#### Defined in

[valueObject/Party.ts:157](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L157)

***

### create()

> `static` **create**(`props`): [`Party`](../wiki/Class.Party)

#### Parameters

##### props

[`IParty`](../wiki/Interface.IParty)

#### Returns

[`Party`](../wiki/Class.Party)

#### Defined in

[valueObject/Party.ts:27](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Party.ts#L27)
