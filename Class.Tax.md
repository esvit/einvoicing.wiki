[einvoicing](../wiki/globals) / Tax

# Class: Tax

## Extends

- [`Entity`](../wiki/Class.Entity)\<[`ITax`](../wiki/Interface.ITax), `string`, [`TaxId`](../wiki/Class.TaxId)\>

## Constructors

### new Tax()

> `protected` **new Tax**(`props`, `id`?): [`Tax`](../wiki/Class.Tax)

#### Parameters

##### props

[`ITax`](../wiki/Interface.ITax)

##### id?

`string` | [`TaxId`](../wiki/Class.TaxId)

#### Returns

[`Tax`](../wiki/Class.Tax)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`constructor`](../wiki/Class.Entity#constructors)

#### Defined in

[base/Entity.ts:20](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L20)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`TaxId`](../wiki/Class.TaxId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:17](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L17)

***

### props

> `protected` **props**: [`ITax`](../wiki/Interface.ITax)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L18)

## Accessors

### currency

#### Get Signature

> **get** **currency**(): [`CurrencyCode`](../wiki/Class.CurrencyCode)

Get the currency.

##### Returns

[`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Set Signature

> **set** **currency**(`value`): `void`

Set the currency.

##### Parameters

###### value

[`CurrencyCode`](../wiki/Class.CurrencyCode)

##### Returns

`void`

#### Defined in

[entity/Tax.ts:34](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L34)

***

### id

#### Get Signature

> **get** **id**(): [`TaxId`](../wiki/Class.TaxId)

Get the tax ID.

##### Returns

[`TaxId`](../wiki/Class.TaxId)

#### Set Signature

> **set** **id**(`value`): `void`

Set the tax ID.

##### Parameters

###### value

[`TaxId`](../wiki/Class.TaxId)

##### Returns

`void`

#### Overrides

[`Entity`](../wiki/Class.Entity).[`id`](../wiki/Class.Entity#id-1)

#### Defined in

[entity/Tax.ts:20](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L20)

***

### percent

#### Get Signature

> **get** **percent**(): `number`

Get the percent.

##### Returns

`number`

#### Set Signature

> **set** **percent**(`value`): `void`

Set the percent.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/Tax.ts:76](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L76)

***

### taxableAmount

#### Get Signature

> **get** **taxableAmount**(): `number`

Get the taxable amount.

##### Returns

`number`

#### Set Signature

> **set** **taxableAmount**(`value`): `void`

Set the taxable amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/Tax.ts:48](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L48)

***

### taxAmount

#### Get Signature

> **get** **taxAmount**(): `number`

Get the tax amount.

##### Returns

`number`

#### Set Signature

> **set** **taxAmount**(`value`): `void`

Set the tax amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/Tax.ts:62](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L62)

***

### taxExemptionReason

#### Get Signature

> **get** **taxExemptionReason**(): `string`

Get the tax exemption reason.

##### Returns

`string`

#### Set Signature

> **set** **taxExemptionReason**(`value`): `void`

Set the tax exemption reason.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Tax.ts:90](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L90)

***

### taxExemptionReasonCode

#### Get Signature

> **get** **taxExemptionReasonCode**(): `string`

Get the tax exemption reason code.

##### Returns

`string`

#### Set Signature

> **set** **taxExemptionReasonCode**(`value`): `void`

Set the tax exemption reason code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Tax.ts:104](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L104)

## Methods

### equals()

> **equals**(`object`?): `boolean`

#### Parameters

##### object?

[`Entity`](../wiki/Class.Entity)\<[`ITax`](../wiki/Interface.ITax), `string`, [`TaxId`](../wiki/Class.TaxId)\>

#### Returns

`boolean`

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`equals`](../wiki/Class.Entity#equals)

#### Defined in

[base/Entity.ts:29](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L29)

***

### toJSON()

> **toJSON**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:53](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L53)

***

### toPrimitive()

> **toPrimitive**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/Tax.ts:115](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L115)

***

### create()

> `static` **create**(`props`): [`Tax`](../wiki/Class.Tax)

#### Parameters

##### props

[`ITax`](../wiki/Interface.ITax)

#### Returns

[`Tax`](../wiki/Class.Tax)

#### Defined in

[entity/Tax.ts:13](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Tax.ts#L13)
