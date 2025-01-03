[einvoicing](../wiki/globals) / Entity

# Class: `abstract` Entity\<T, E, H\>

## Extended by

- [`Document`](../wiki/Class.Document)
- [`DocumentLine`](../wiki/Class.DocumentLine)
- [`Tax`](../wiki/Class.Tax)

## Type Parameters

• **T**

• **E**

• **H** *extends* [`EntityId`](../wiki/Class.EntityId)\<`E`\>

## Constructors

### new Entity()

> `protected` **new Entity**\<`T`, `E`, `H`\>(`props`, `id`?): [`Entity`](../wiki/Class.Entity)\<`T`, `E`, `H`\>

#### Parameters

##### props

`T`

##### id?

`E` | `H`

#### Returns

[`Entity`](../wiki/Class.Entity)\<`T`, `E`, `H`\>

#### Defined in

[base/Entity.ts:20](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L20)

## Properties

### \_id

> `protected` `readonly` **\_id**: `H`

#### Defined in

[base/Entity.ts:17](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L17)

***

### props

> `protected` **props**: `T`

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L18)

## Accessors

### id

#### Get Signature

> **get** **id**(): `H`

##### Returns

`H`

#### Defined in

[base/Entity.ts:45](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L45)

## Methods

### equals()

> **equals**(`object`?): `boolean`

#### Parameters

##### object?

[`Entity`](../wiki/Class.Entity)\<`T`, `E`, `H`\>

#### Returns

`boolean`

#### Defined in

[base/Entity.ts:29](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L29)

***

### toJSON()

> **toJSON**(): `T`

#### Returns

`T`

#### Defined in

[base/Entity.ts:53](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L53)

***

### toPrimitive()

> **toPrimitive**(): `T`

#### Returns

`T`

#### Defined in

[base/Entity.ts:49](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L49)
