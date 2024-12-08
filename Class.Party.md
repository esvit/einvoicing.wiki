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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IParty`](../wiki/Interface.IParty)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L16)

## Accessors

### additionalIdentifiers

#### Get Signature

> **get** **additionalIdentifiers**(): `string`[]

Get the additional identifiers.

##### Returns

`string`[]

#### Set Signature

> **set** **additionalIdentifiers**(`value`): `void`

Set the additional identifiers.

##### Parameters

###### value

`string`[]

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:161](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L161)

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

[valueObject/Party.ts:49](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L49)

***

### companyId

#### Get Signature

> **get** **companyId**(): `string`

Get the company ID.

##### Returns

`string`

#### Set Signature

> **set** **companyId**(`value`): `void`

Set the company ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:77](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L77)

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

[valueObject/Party.ts:105](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L105)

***

### contactEmail

#### Get Signature

> **get** **contactEmail**(): `string`

Get the contact email.

##### Returns

`string`

#### Set Signature

> **set** **contactEmail**(`value`): `void`

Set the contact email.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:133](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L133)

***

### contactName

#### Get Signature

> **get** **contactName**(): `string`

Get the contact name.

##### Returns

`string`

#### Set Signature

> **set** **contactName**(`value`): `void`

Set the contact name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:119](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L119)

***

### contactPhone

#### Get Signature

> **get** **contactPhone**(): `string`

Get the contact phone.

##### Returns

`string`

#### Set Signature

> **set** **contactPhone**(`value`): `void`

Set the contact phone.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:147](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L147)

***

### endpointId

#### Get Signature

> **get** **endpointId**(): `string`

Get the endpoint ID.

##### Returns

`string`

#### Set Signature

> **set** **endpointId**(`value`): `void`

Set the endpoint ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:35](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L35)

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

[valueObject/Party.ts:63](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L63)

***

### taxRegistrationId

#### Get Signature

> **get** **taxRegistrationId**(): `object`

Get the tax registration ID.

##### Returns

`object`

###### companyId?

> `optional` **companyId**: `string`

###### taxScheme?

> `optional` **taxScheme**: `string`

#### Set Signature

> **set** **taxRegistrationId**(`value`): `void`

Set the tax registration ID.

##### Parameters

###### value

###### companyId

`string`

###### taxScheme

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:189](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L189)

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

[valueObject/Party.ts:91](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L91)

***

### vatNumber

#### Get Signature

> **get** **vatNumber**(): `string`

Get the VAT number.

##### Returns

`string`

#### Set Signature

> **set** **vatNumber**(`value`): `void`

Set the VAT number.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Party.ts:175](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L175)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IParty`](../wiki/Interface.IParty)

#### Returns

[`IParty`](../wiki/Interface.IParty)

#### Defined in

[valueObject/Party.ts:200](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L200)

***

### create()

> `static` **create**(`props`): [`Party`](../wiki/Class.Party)

#### Parameters

##### props

[`IParty`](../wiki/Interface.IParty)

#### Returns

[`Party`](../wiki/Class.Party)

#### Defined in

[valueObject/Party.ts:28](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Party.ts#L28)
