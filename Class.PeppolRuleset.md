[einvoicing](../wiki/globals) / PeppolRuleset

# Class: PeppolRuleset

## Extends

- [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

## Constructors

### new PeppolRuleset()

> **new PeppolRuleset**(): [`PeppolRuleset`](../wiki/Class.PeppolRuleset)

#### Returns

[`PeppolRuleset`](../wiki/Class.PeppolRuleset)

#### Inherited from

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`constructor`](../wiki/Class.AbstractRuleset#constructors)

## Accessors

### rules

#### Get Signature

> **get** **rules**(): `object`

##### Returns

`object`

#### Overrides

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`rules`](../wiki/Class.AbstractRuleset#rules)

#### Defined in

[ruleset/PeppolRuleset.ts:16](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/ruleset/PeppolRuleset.ts#L16)

## Methods

### getCustomizationID()

> **getCustomizationID**(): `string`

#### Returns

`string`

#### Overrides

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`getCustomizationID`](../wiki/Class.AbstractRuleset#getcustomizationid)

#### Defined in

[ruleset/PeppolRuleset.ts:12](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/ruleset/PeppolRuleset.ts#L12)

***

### validate()

> **validate**(`document`): `IValidationResult`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`IValidationResult`

#### Inherited from

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`validate`](../wiki/Class.AbstractRuleset#validate)

#### Defined in

[ruleset/AbstractRuleset.ts:26](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/ruleset/AbstractRuleset.ts#L26)
