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

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`TaxId`](../wiki/Class.TaxId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: [`ITax`](../wiki/Interface.ITax)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L16)

## Accessors

### id

#### Get Signature

> **get** **id**(): `H`

##### Returns

`H`

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`id`](../wiki/Class.Entity#id-1)

#### Defined in

[base/Entity.ts:43](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L43)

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

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/Tax.ts:17](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/Tax.ts#L17)

***

### create()

> `static` **create**(`props`): [`Tax`](../wiki/Class.Tax)

#### Parameters

##### props

[`ITax`](../wiki/Interface.ITax)

#### Returns

[`Tax`](../wiki/Class.Tax)

#### Defined in

[entity/Tax.ts:13](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/Tax.ts#L13)
