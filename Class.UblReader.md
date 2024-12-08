[einvoicing](../wiki/globals) / UblReader

# Class: UblReader

## Link

https://docs.peppol.eu/poacc/billing/3.0/2024-Q2/syntax/ubl-invoice/tree/

## Extends

- [`AbstractReader`](../wiki/Class.AbstractReader)

## Constructors

### new UblReader()

> **new UblReader**(): [`UblReader`](../wiki/Class.UblReader)

#### Returns

[`UblReader`](../wiki/Class.UblReader)

#### Inherited from

[`AbstractReader`](../wiki/Class.AbstractReader).[`constructor`](../wiki/Class.AbstractReader#constructors)

## Methods

### addressFromXmlNode()

> **addressFromXmlNode**(`node`): [`Address`](../wiki/Class.Address)

#### Parameters

##### node

`any`

#### Returns

[`Address`](../wiki/Class.Address)

#### Defined in

[readers/UblReader.ts:315](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L315)

***

### allowanceOrChargeFromXmlNode()

> **allowanceOrChargeFromXmlNode**(`node`, `taxes`): [`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Parameters

##### node

`any`

##### taxes

[`Tax`](../wiki/Class.Tax)[]

#### Returns

[`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Defined in

[readers/UblReader.ts:335](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L335)

***

### deliveryFromXmlNode()

> **deliveryFromXmlNode**(`node`): [`Delivery`](../wiki/Class.Delivery)

#### Parameters

##### node

`any`

#### Returns

[`Delivery`](../wiki/Class.Delivery)

#### Defined in

[readers/UblReader.ts:259](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L259)

***

### documentLineFromXmlNode()

> **documentLineFromXmlNode**(`node`, `documentType`, `taxes`): [`DocumentLine`](../wiki/Class.DocumentLine)

#### Parameters

##### node

`any`

##### documentType

`DocumentTypes`

##### taxes

[`Tax`](../wiki/Class.Tax)[]

#### Returns

[`DocumentLine`](../wiki/Class.DocumentLine)

#### Defined in

[readers/UblReader.ts:368](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L368)

***

### partyFromXmlNode()

> **partyFromXmlNode**(`node`): [`Party`](../wiki/Class.Party)

#### Parameters

##### node

`any`

#### Returns

[`Party`](../wiki/Class.Party)

#### Defined in

[readers/UblReader.ts:205](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L205)

***

### payeeFromXmlNode()

> **payeeFromXmlNode**(`node`): [`Payee`](../wiki/Class.Payee)

#### Parameters

##### node

`any`

#### Returns

[`Payee`](../wiki/Class.Payee)

#### Defined in

[readers/UblReader.ts:244](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L244)

***

### paymentFromXmlNode()

> **paymentFromXmlNode**(`node`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### node

`any`

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Defined in

[readers/UblReader.ts:271](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L271)

***

### periodFromXmlNode()

> **periodFromXmlNode**(`node`): `object`

#### Parameters

##### node

`any`

#### Returns

`object`

##### periodEnd

> **periodEnd**: [`DateOnly`](../wiki/Class.DateOnly)

##### periodStart

> **periodStart**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[readers/UblReader.ts:358](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L358)

***

### read()

> **read**(`content`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### content

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Overrides

[`AbstractReader`](../wiki/Class.AbstractReader).[`read`](../wiki/Class.AbstractReader#read)

#### Defined in

[readers/UblReader.ts:41](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/UblReader.ts#L41)

***

### readFromFile()

> **readFromFile**(`filename`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### filename

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Inherited from

[`AbstractReader`](../wiki/Class.AbstractReader).[`readFromFile`](../wiki/Class.AbstractReader#readfromfile)

#### Defined in

[readers/AbstractReader.ts:15](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/readers/AbstractReader.ts#L15)
