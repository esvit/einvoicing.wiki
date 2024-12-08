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

[readers/AbstractReader.ts:13](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/readers/AbstractReader.ts#L13)

***

### readFromFile()

> **readFromFile**(`filename`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### filename

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Defined in

[readers/AbstractReader.ts:15](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/readers/AbstractReader.ts#L15)
