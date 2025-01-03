[einvoicing](../wiki/globals) / UblWriter

# Class: UblWriter

## Extends

- [`AbstractWriter`](../wiki/Class.AbstractWriter)

## Constructors

### new UblWriter()

> **new UblWriter**(): [`UblWriter`](../wiki/Class.UblWriter)

#### Returns

[`UblWriter`](../wiki/Class.UblWriter)

#### Inherited from

[`AbstractWriter`](../wiki/Class.AbstractWriter).[`constructor`](../wiki/Class.AbstractWriter#constructors)

## Methods

### addressToXmlNode()

> **addressToXmlNode**(`address`): `object`

#### Parameters

##### address

[`Address`](../wiki/Class.Address)

#### Returns

`object`

##### cac:Country

> **cac:Country**: `object`

###### cac:Country.cbc:IdentificationCode

> **cbc:IdentificationCode**: `string` = `address.countryCode`

##### cbc:AdditionalStreetName

> **cbc:AdditionalStreetName**: `string`

##### cbc:CityName

> **cbc:CityName**: `string` = `address.cityName`

##### cbc:CountrySubentity

> **cbc:CountrySubentity**: `string` = `address.subdivision`

##### cbc:PostalZone

> **cbc:PostalZone**: `string` = `address.postalZone`

##### cbc:StreetName

> **cbc:StreetName**: `string` = `address.streetName`

#### Defined in

[writers/UblWriter.ts:294](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/writers/UblWriter.ts#L294)

***

### allowanceChargeToXmlNode()

> **allowanceChargeToXmlNode**(`charge`, `currency`): `object`

#### Parameters

##### charge

[`AllowanceCharge`](../wiki/Class.AllowanceCharge)

##### currency

[`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Returns

`object`

##### cac:TaxCategory

> **cac:TaxCategory**: `object`

###### cac:TaxCategory.cac:TaxScheme

> **cac:TaxScheme**: `object`

###### cac:TaxCategory.cac:TaxScheme.cbc:ID

> **cbc:ID**: `string` = `'VAT'`

###### cac:TaxCategory.cbc:ID

> **cbc:ID**: `string`

###### cac:TaxCategory.cbc:Percent

> **cbc:Percent**: `string`

###### cac:TaxCategory.cbc:TaxExemptionReason

> **cbc:TaxExemptionReason**: `string` = `charge.tax.taxExemptionReason`

###### cac:TaxCategory.cbc:TaxExemptionReasonCode

> **cbc:TaxExemptionReasonCode**: `string` = `charge.tax.taxExemptionReasonCode`

##### cbc:AllowanceChargeReason

> **cbc:AllowanceChargeReason**: `string` = `charge.reasonText`

##### cbc:AllowanceChargeReasonCode

> **cbc:AllowanceChargeReasonCode**: `string` = `charge.reasonCode`

##### cbc:Amount

> **cbc:Amount**: `object`

###### cbc:Amount.#text

> **#text**: `string`

###### cbc:Amount.attr\_currencyID

> **attr\_currencyID**: `string`

##### cbc:BaseAmount

> **cbc:BaseAmount**: `object`

###### cbc:BaseAmount.#text

> **#text**: `string`

###### cbc:BaseAmount.attr\_currencyID

> **attr\_currencyID**: `string`

##### cbc:ChargeIndicator

> **cbc:ChargeIndicator**: `boolean` = `charge.isCharge`

##### cbc:MultiplierFactorNumeric

> **cbc:MultiplierFactorNumeric**: `string`

#### Defined in

[writers/UblWriter.ts:307](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/writers/UblWriter.ts#L307)

***

### partyToXmlNode()

> **partyToXmlNode**(`party`): `object`

#### Parameters

##### party

[`Party`](../wiki/Class.Party)

#### Returns

`object`

##### cac:Contact

> **cac:Contact**: `object`

###### cac:Contact.cbc:ElectronicMail

> **cbc:ElectronicMail**: `string` = `party.contact.email`

###### cac:Contact.cbc:Name

> **cbc:Name**: `string` = `party.contact.name`

###### cac:Contact.cbc:Telephone

> **cbc:Telephone**: `string` = `party.contact.phone`

##### cac:PartyIdentification

> **cac:PartyIdentification**: `object`[]

##### cac:PartyLegalEntity

> **cac:PartyLegalEntity**: `object`

###### cac:PartyLegalEntity.cbc:CompanyID

> **cbc:CompanyID**: `object`

###### cac:PartyLegalEntity.cbc:CompanyID.#text

> **#text**: `string`

###### cac:PartyLegalEntity.cbc:CompanyLegalForm

> **cbc:CompanyLegalForm**: `string` = `party.companyLegalForm`

###### cac:PartyLegalEntity.cbc:RegistrationName

> **cbc:RegistrationName**: `string` = `party.legalName`

##### cac:PartyName

> **cac:PartyName**: `object`

###### cac:PartyName.cbc:Name

> **cbc:Name**: `string` = `party.tradingName`

##### cac:PartyTaxScheme

> **cac:PartyTaxScheme**: `object`[]

##### cac:PostalAddress

> **cac:PostalAddress**: `object`

###### cac:PostalAddress.cac:Country

> **cac:Country**: `object`

###### cac:PostalAddress.cac:Country.cbc:IdentificationCode

> **cbc:IdentificationCode**: `string` = `address.countryCode`

###### cac:PostalAddress.cbc:AdditionalStreetName

> **cbc:AdditionalStreetName**: `string`

###### cac:PostalAddress.cbc:CityName

> **cbc:CityName**: `string` = `address.cityName`

###### cac:PostalAddress.cbc:CountrySubentity

> **cbc:CountrySubentity**: `string` = `address.subdivision`

###### cac:PostalAddress.cbc:PostalZone

> **cbc:PostalZone**: `string` = `address.postalZone`

###### cac:PostalAddress.cbc:StreetName

> **cbc:StreetName**: `string` = `address.streetName`

##### cbc:EndpointID

> **cbc:EndpointID**: `object`

###### cbc:EndpointID.#text

> **#text**: `string`

#### Defined in

[writers/UblWriter.ts:265](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/writers/UblWriter.ts#L265)

***

### write()

> **write**(`document`): `string`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`string`

#### Overrides

[`AbstractWriter`](../wiki/Class.AbstractWriter).[`write`](../wiki/Class.AbstractWriter#write)

#### Defined in

[writers/UblWriter.ts:19](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/writers/UblWriter.ts#L19)

***

### writeToFile()

> **writeToFile**(`document`, `filename`): `Promise`\<`void`\>

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

##### filename

`string`

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`AbstractWriter`](../wiki/Class.AbstractWriter).[`writeToFile`](../wiki/Class.AbstractWriter#writetofile)

#### Defined in

[writers/AbstractWriter.ts:14](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/writers/AbstractWriter.ts#L14)
