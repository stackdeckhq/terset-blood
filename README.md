# terset-blood

> **Experimental / pre-alpha.** This standalone prototype pins Blood v0.0.25.
> Blood is pre-alpha and has no central package registry. Use a local checkout.

Terset encodes a JSON object or array as compact text for language model prompts.
This library has zero runtime dependencies. Its manifest declares `caps: []`.
Only tests need filesystem and environment access.

The default Compact profile writes Format 1.7. Readable writes Format 1.5.
The decoder accepts canonical documents in Formats 1.0 through 1.7.
The Write profile, Log profile and CLI are outside this prototype.

## Quick start

This example runs in the package's `terset` namespace. Use `rules_for` for
guidance tailored to one document, or `static_rules` for a reusable prompt.
Use `encode_with_rules` when you need both the text and its guidance.

```blood
namespace terset

test "quick start" {
    let value = parse_json(r#"[{"a":1,"b":"x"},{"a":2,"b":"y"}]"#)?
    let text = encode(value)?
    assert decode(text)? == value

    let rules = rules_for(text)?
    let compact = EncodeOptions {}
    let guidance = static_rules(compact)
    assert guidance.contains("@dict")

    let readable = EncodeOptions.with_profile(.Readable)
    let plain = encode_with(value, readable)?
    assert decode(plain)? == value

    let pair = encode_with_rules(value, compact)?
    assert pair.text == text && pair.rules == rules
}
```

To pin a format, pass an option such as `EncodeOptions { format: .V1_6 }`.
Invalid inputs return a typed `Error`. JSON roots must be objects or arrays.
The maximum JSON depth is 500.

## Verification

Verified against Terset commit `7ca5999` across all eight formats, including
353 positive cases (three stress recipes), 168 rejections and 19 rejection
error fixtures. Tests also check all 10 entries in `static-rules.json` and
29 prompt guidance examples in `rules-cases.json`. The benchmark test reads
the 11 payloads from the upstream site's `count-cases.json`.

Install Blood 0.0.25 and place the upstream checkout at `../terset` next to
this repository. Run from the root of this checkout.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood lint
blood test
blood test --engine native --release
```

For another checkout location, set both paths before running the tests.
The benchmark test resolves the site data relative to the conformance folder.

```sh
export TERSET_CONFORMANCE_DIR=/path/to/terset/conformance
export TERSET_RULES_CASES_PATH=/path/to/terset/packages/terset/tests/rules-cases.json
```

## Untrusted input

Bound input size before calling `decode` or `rules_for`. Canonical validation
can re-encode the document several times. Dictionary expansion and generated
columns can also increase memory use. Choose limits for your workload.

## License and trademarks

[MIT](LICENSE). Copyright 2026 TrueWear, LLC.

The MIT license covers the code in this repository, not trademarks. "Terset", "StackDeck" and their logos and brand marks remain the property of TrueWear, LLC. Forks and derivative works may not use these names or marks in a way that implies endorsement or official affiliation.
