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

[readers/AbstractReader.ts:12](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/readers/AbstractReader.ts#L12)

***

### readFromFile()

> **readFromFile**(`filename`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### filename

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Defined in

[readers/AbstractReader.ts:14](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/readers/AbstractReader.ts#L14)
