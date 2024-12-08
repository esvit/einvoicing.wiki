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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPayee`](../wiki/Interface.IPayee)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/base/ValueObject.ts#L16)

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

[valueObject/Payee.ts:53](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/Payee.ts#L53)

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

[valueObject/Payee.ts:39](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/Payee.ts#L39)

***

### name

#### Get Signature

> **get** **name**(): `string`

Get the payee name.

##### Returns

`string`

#### Set Signature

> **set** **name**(`value`): `void`

Set the payee name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Payee.ts:25](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/Payee.ts#L25)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPayee`](../wiki/Interface.IPayee)

#### Returns

[`IPayee`](../wiki/Interface.IPayee)

#### Defined in

[valueObject/Payee.ts:64](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/Payee.ts#L64)

***

### create()

> `static` **create**(`props`): [`Payee`](../wiki/Class.Payee)

#### Parameters

##### props

[`IPayee`](../wiki/Interface.IPayee)

#### Returns

[`Payee`](../wiki/Class.Payee)

#### Defined in

[valueObject/Payee.ts:18](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/valueObject/Payee.ts#L18)
