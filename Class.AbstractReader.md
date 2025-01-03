[einvoicing](../wiki/globals) / AbstractReader

# Class: `abstract` AbstractReader

## Extended by

- [`UblReader`](../wiki/Class.UblReader)

## Constructors

### new AbstractReader()

> **new AbstractReader**(): [`AbstractReader`](../wiki/Class.AbstractReader)

#### Returns

[`AbstractReader`](../wiki/Class.AbstractReader)

## Methods

### read()

> `abstract` **read**(`content`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### content

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Defined in

[readers/AbstractReader.ts:12](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/readers/AbstractReader.ts#L12)

***

### readFromFile()

> **readFromFile**(`filename`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### filename

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Defined in

[readers/AbstractReader.ts:14](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/readers/AbstractReader.ts#L14)
