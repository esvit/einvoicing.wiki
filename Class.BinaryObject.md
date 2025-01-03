[einvoicing](../wiki/globals) / BinaryObject

# Class: BinaryObject

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IBinaryObject`](../wiki/Interface.IBinaryObject)\>

## Constructors

### new BinaryObject()

> `protected` **new BinaryObject**(`props`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### props

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/ValueObject.ts#L16)

## Accessors

### content

#### Get Signature

> **get** **content**(): `string`

Get the content.

##### Returns

`string`

#### Set Signature

> **set** **content**(`value`): `void`

Set the content.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/BinaryObject.ts:62](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/valueObject/BinaryObject.ts#L62)

***

### filename

#### Get Signature

> **get** **filename**(): `string`

Get the filename.

##### Returns

`string`

#### Set Signature

> **set** **filename**(`value`): `void`

Set the filename.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/BinaryObject.ts:48](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/valueObject/BinaryObject.ts#L48)

***

### mimeCode

#### Get Signature

> **get** **mimeCode**(): `string`

Get the MIME code.

##### Returns

`string`

#### Set Signature

> **set** **mimeCode**(`value`): `void`

Set the MIME code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/BinaryObject.ts:34](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/valueObject/BinaryObject.ts#L34)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IBinaryObject`](../wiki/Interface.IBinaryObject)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:73](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/valueObject/BinaryObject.ts#L73)

***

### create()

> `static` **create**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

[`IBinaryObject`](../wiki/Interface.IBinaryObject)

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:17](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/valueObject/BinaryObject.ts#L17)

***

### createFromBase64()

> `static` **createFromBase64**(`ref`): [`BinaryObject`](../wiki/Class.BinaryObject)

#### Parameters

##### ref

`Omit`\<[`IBinaryObject`](../wiki/Interface.IBinaryObject), `"content"`\> & `object`

#### Returns

[`BinaryObject`](../wiki/Class.BinaryObject)

#### Defined in

[valueObject/BinaryObject.ts:21](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/valueObject/BinaryObject.ts#L21)
