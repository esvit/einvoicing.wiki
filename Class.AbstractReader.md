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

[readers/AbstractReader.ts:13](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/readers/AbstractReader.ts#L13)

***

### readFromFile()

> **readFromFile**(`filename`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### filename

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Defined in

[readers/AbstractReader.ts:15](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/readers/AbstractReader.ts#L15)
