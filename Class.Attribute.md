[einvoicing](../wiki/globals) / Attribute

# Class: Attribute

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IAttribute`](../wiki/Interface.IAttribute)\>

## Constructors

### new Attribute()

> `protected` **new Attribute**(`props`): [`Attribute`](../wiki/Class.Attribute)

#### Parameters

##### props

[`IAttribute`](../wiki/Interface.IAttribute)

#### Returns

[`Attribute`](../wiki/Class.Attribute)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAttribute`](../wiki/Interface.IAttribute)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/ValueObject.ts#L16)

## Accessors

### name

#### Get Signature

> **get** **name**(): `string`

Get the attribute name.

##### Returns

`string`

#### Set Signature

> **set** **name**(`value`): `void`

Set the attribute name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Attribute.ts:24](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/valueObject/Attribute.ts#L24)

***

### value

#### Get Signature

> **get** **value**(): `string`

Get the attribute value.

##### Returns

`string`

#### Set Signature

> **set** **value**(`value`): `void`

Set the attribute value.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Attribute.ts:38](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/valueObject/Attribute.ts#L38)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IAttribute`](../wiki/Interface.IAttribute)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAttribute`](../wiki/Interface.IAttribute)

#### Returns

[`IAttribute`](../wiki/Interface.IAttribute)

#### Defined in

[valueObject/Attribute.ts:49](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/valueObject/Attribute.ts#L49)

***

### create()

> `static` **create**(`ref`): [`Attribute`](../wiki/Class.Attribute)

#### Parameters

##### ref

[`IAttribute`](../wiki/Interface.IAttribute)

#### Returns

[`Attribute`](../wiki/Class.Attribute)

#### Defined in

[valueObject/Attribute.ts:17](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/valueObject/Attribute.ts#L17)
