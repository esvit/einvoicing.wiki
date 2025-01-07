[einvoicing](../wiki/globals) / AllowanceCharge

# Class: AllowanceCharge

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IAllowanceCharge`](../wiki/Interface.IAllowanceCharge)\>

## Constructors

### new AllowanceCharge()

> `protected` **new AllowanceCharge**(`props`): [`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Parameters

##### props

[`IAllowanceCharge`](../wiki/Interface.IAllowanceCharge)

#### Returns

[`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAllowanceCharge`](../wiki/Interface.IAllowanceCharge)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L16)

## Accessors

### amount

#### Get Signature

> **get** **amount**(): `number`

Get the amount.

##### Returns

`number`

#### Set Signature

> **set** **amount**(`value`): `void`

Set the amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[valueObject/AllowanceCharge.ts:106](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L106)

***

### baseAmount

#### Get Signature

> **get** **baseAmount**(): `number`

Get the base amount.

##### Returns

`number`

#### Set Signature

> **set** **baseAmount**(`value`): `void`

Set the base amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[valueObject/AllowanceCharge.ts:92](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L92)

***

### factorAmount

#### Get Signature

> **get** **factorAmount**(): `number`

Get the factor amount.

##### Returns

`number`

#### Set Signature

> **set** **factorAmount**(`value`): `void`

Set the factor amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[valueObject/AllowanceCharge.ts:78](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L78)

***

### isCharge

#### Get Signature

> **get** **isCharge**(): `boolean`

Get whether it is a charge.

##### Returns

`boolean`

#### Set Signature

> **set** **isCharge**(`value`): `void`

Set whether it is a charge.

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Defined in

[valueObject/AllowanceCharge.ts:36](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L36)

***

### isPercentage

#### Get Signature

> **get** **isPercentage**(): `boolean`

##### Returns

`boolean`

#### Defined in

[valueObject/AllowanceCharge.ts:29](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L29)

***

### reasonCode

#### Get Signature

> **get** **reasonCode**(): `string`

Get the reason code.

##### Returns

`string`

#### Set Signature

> **set** **reasonCode**(`value`): `void`

Set the reason code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/AllowanceCharge.ts:50](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L50)

***

### reasonText

#### Get Signature

> **get** **reasonText**(): `string`

Get the reason text.

##### Returns

`string`

#### Set Signature

> **set** **reasonText**(`value`): `void`

Set the reason text.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/AllowanceCharge.ts:64](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L64)

***

### tax

#### Get Signature

> **get** **tax**(): [`Tax`](../wiki/Class.Tax)

Get the tax.

##### Returns

[`Tax`](../wiki/Class.Tax)

#### Set Signature

> **set** **tax**(`value`): `void`

Set the tax.

##### Parameters

###### value

[`Tax`](../wiki/Class.Tax)

##### Returns

`void`

#### Defined in

[valueObject/AllowanceCharge.ts:120](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L120)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IAllowanceCharge`](../wiki/Interface.IAllowanceCharge)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAllowanceCharge`](../wiki/Interface.IAllowanceCharge)

#### Returns

[`IAllowanceCharge`](../wiki/Interface.IAllowanceCharge)

#### Defined in

[valueObject/AllowanceCharge.ts:131](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L131)

***

### create()

> `static` **create**(`ref`): [`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Parameters

##### ref

[`IAllowanceCharge`](../wiki/Interface.IAllowanceCharge)

#### Returns

[`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Defined in

[valueObject/AllowanceCharge.ts:22](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/AllowanceCharge.ts#L22)
