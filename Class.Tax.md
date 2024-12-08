[einvoicing](../wiki/globals) / Tax

# Class: Tax

## Extends

- `Entity`\<[`ITax`](../wiki/Interface.ITax), `string`, [`TaxId`](../wiki/Class.TaxId)\>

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

`Entity<ITax, string, TaxId>.constructor`

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`TaxId`](../wiki/Class.TaxId)

#### Inherited from

`Entity._id`

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: [`ITax`](../wiki/Interface.ITax)

#### Inherited from

`Entity.props`

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L16)

## Accessors

### id

#### Get Signature

> **get** **id**(): `H`

##### Returns

`H`

#### Inherited from

`Entity.id`

#### Defined in

[base/Entity.ts:43](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L43)

## Methods

### equals()

> **equals**(`object`?): `boolean`

#### Parameters

##### object?

`Entity`\<[`ITax`](../wiki/Interface.ITax), `string`, [`TaxId`](../wiki/Class.TaxId)\>

#### Returns

`boolean`

#### Inherited from

`Entity.equals`

#### Defined in

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Inherited from

`Entity.toJSON`

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): [`ITax`](../wiki/Interface.ITax)

#### Returns

[`ITax`](../wiki/Interface.ITax)

#### Overrides

`Entity.toPrimitive`

#### Defined in

[entity/Tax.ts:17](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/entity/Tax.ts#L17)

***

### create()

> `static` **create**(`props`): [`Tax`](../wiki/Class.Tax)

#### Parameters

##### props

[`ITax`](../wiki/Interface.ITax)

#### Returns

[`Tax`](../wiki/Class.Tax)

#### Defined in

[entity/Tax.ts:13](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/entity/Tax.ts#L13)
