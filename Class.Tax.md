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

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`TaxId`](../wiki/Class.TaxId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: [`ITax`](../wiki/Interface.ITax)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L16)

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

[entity/Tax.ts:35](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L35)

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

[entity/Tax.ts:21](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L21)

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

[entity/Tax.ts:77](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L77)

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

[entity/Tax.ts:49](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L49)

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

[entity/Tax.ts:63](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L63)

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

[entity/Tax.ts:91](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L91)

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

[entity/Tax.ts:105](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L105)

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

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/Tax.ts:116](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L116)

***

### create()

> `static` **create**(`props`): [`Tax`](../wiki/Class.Tax)

#### Parameters

##### props

[`ITax`](../wiki/Interface.ITax)

#### Returns

[`Tax`](../wiki/Class.Tax)

#### Defined in

[entity/Tax.ts:14](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/entity/Tax.ts#L14)
