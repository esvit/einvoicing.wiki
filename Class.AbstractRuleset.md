[einvoicing](../wiki/globals) / AbstractRuleset

# Class: `abstract` AbstractRuleset

## Extended by

- [`PeppolRuleset`](../wiki/Class.PeppolRuleset)

## Constructors

### new AbstractRuleset()

> **new AbstractRuleset**(): [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

#### Returns

[`AbstractRuleset`](../wiki/Class.AbstractRuleset)

## Accessors

### rules

#### Get Signature

> **get** `abstract` **rules**(): `object`

##### Returns

`object`

#### Defined in

[ruleset/AbstractRuleset.ts:25](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/ruleset/AbstractRuleset.ts#L25)

## Methods

### getCustomizationID()

> `abstract` **getCustomizationID**(): `string`

#### Returns

`string`

#### Defined in

[ruleset/AbstractRuleset.ts:23](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/ruleset/AbstractRuleset.ts#L23)

***

### validate()

> **validate**(`document`): `IValidationResult`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`IValidationResult`

#### Defined in

[ruleset/AbstractRuleset.ts:27](https://github.com/esvit/einvoicing/blob/4bbaa7c17eec8c9bec95f4feca80bc482b5a57ee/src/ruleset/AbstractRuleset.ts#L27)
