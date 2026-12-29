# [DRAFT] Text Selection Coordinates Community Group Charter

Public proposal for discussion. This initial draft has no effective date. Proposed by Kirill Shebetov · [beforeword.xyz@gmail.com](mailto:beforeword.xyz@gmail.com)

## Goals

A reader highlights a passage in a browser. An editor opens it for review, and a storage service retrieves the corresponding bytes. How can each tool recover exactly the passage the reader selected?

The group would compare ways to map positions in a given text between UTF-8 byte offsets, UTF-16 code unit offsets and Unicode code point offsets. The aim is to help implementers reproduce both successful selections and cases where the available information cannot identify a unique passage.

## Scope of Work

The group would study how tools identify the text and its revision, declare the unit and origin of an offset, convert both ends of a selection and check the result against the source. Examples would cover logical text order, ranges across text nodes, line endings, combining marks, bidirectional text, malformed input and repeated passages.

### One selection in three coordinate systems

Take the plain text `A😀éZ`. Its exact sequence is `U+0041 U+1F600 U+0065 U+0301 U+005A`. The acute accent is a separate code point. The UTF-8 bytes are `41 F0 9F 98 80 65 CC 81 5A`. Each interval starts at zero-based offset `start` and ends immediately before `end`.

| Selected text | Unicode code points | UTF-8 bytes | UTF-16 code units |
| --- | --- | --- | --- |
| `😀` | `[1, 2)` | `[1, 5)` | `[1, 3)` |
| `é` | `[2, 4)` | `[5, 8)` | `[3, 5)` |
| `Z` | `[4, 5)` | `[8, 9)` | `[5, 6)` |

For this text, a Web Annotation `TextPositionSelector` with `start` 2 and `end` 4 selects `é`. An editor using UTF-16 can check that units 3 through 4 yield the same two code points. Converting those boundaries back should recover the initial interval.

Offset 2 falls inside the emoji in both UTF-8 and UTF-16. Neither position has an exact code point boundary there. Code point offset 3 is a valid boundary between the letter and its accent. A selection ending there would split a grapheme cluster. Test cases would distinguish these situations and expose any rounding or replacement a tool performs.

### When the underlying text changes

- Composing `U+0065 U+0301` into `U+00E9` moves the start of `Z` to code point 3, byte 7 and UTF-16 unit 4. A tool needs to know which version supplied the positions.
- In the HTML fragment `A&amp;B`, `B` begins at UTF-8 byte 6. In the decoded text `A&B` it begins at code point 2. Mapping the markup to text requires a separate extraction step.
- In `red red`, the quote `red` fits two ranges. A tool can use the original position, surrounding text or revision information to distinguish them. If the evidence still fits both, a comparison should record the ambiguity.

### Out of Scope

The group would leave the definitions of encodings, grapheme segmentation, selector syntax and document rendering to their respective standards. It would exclude new wire formats, product certification, judgments about the meaning of selected words and decisions about permission to read or change a resource.

## Deliverables

### Specifications

No Specifications will be produced under the current charter.

### Non-Normative Reports

The proposed interoperability report would document use cases and compare independently reported results. Each result would identify the input, the relevant representation, the operation, the implementation and version, and the observed output or error. The report would distinguish expected results, reproduced observations, disagreements and untested cases.

### Test Suites and Other Software

A machine-readable collection of worked test cases would accompany the report. Each case would give a small input, explicit units and ranges, expected round trips or failure conditions, and a way to check the selected text. Examples would use synthetic or openly licensed material. The group would document how excerpts and even length patterns can expose private information. No executable conformance suite or reference library is planned.

Independent implementers are invited to reproduce even one case, report a discrepancy or contribute a smaller counterexample. A comparison can use any programming language or editor.

## Dependencies or Liaisons

The work would complement the [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/). Its [Text Position Selector](https://www.w3.org/TR/annotation-model/#text-position-selector) counts code points in the logical text prepared according to the model. A [Text Quote Selector](https://www.w3.org/TR/annotation-model/#text-quote-selector) can provide a cross-check in that same text. A [Data Position Selector](https://www.w3.org/TR/annotation-model/#data-position-selector) counts bytes in a particular data representation. The examples would identify the representation used in each comparison.

Other reference points include [DOM range boundary points](https://dom.spec.whatwg.org/#concept-range-bp) and [Character Model for the World Wide Web — String Matching](https://www.w3.org/TR/charmod-norm/). Review from multilingual readers, accessibility specialists, internationalization experts and developers of annotation tools is welcome. No formal liaison is assumed.

## Community and Business Group Process

The [W3C Community and Business Group Process](https://www.w3.org/community/about/process/) governs the group and takes precedence over conflicting charter provisions. Participation and contributions are subject to the applicable [Community Contributor License Agreement](https://www.w3.org/community/about/process/cla/), [Code of Conduct](https://www.w3.org/policies/code-of-conduct/) and [Antitrust and Competition Policy](https://www.w3.org/policies/antitrust-2024/).

## Work Limited to Charter Scope

The group would limit work to the activities above. Adding a Specification would require a substantive charter amendment and an updated public group description.

## Contribution Mechanics

Participants would use the group's public mailing list for contributions, including worked examples and implementation reports. The proposed report and accompanying cases would use the [W3C Software and Document License](https://www.w3.org/copyright/software-license-2023/) where possible.

## Transparency

Technical work, decisions and objections would be publicly archived. If participants hold a meeting, they would post minutes or a summary to the public list so others can review the discussion asynchronously.

## Decision Process

The chairs would seek consensus, invite alternative views and record the reasons for each decision on the public list. Meeting decisions remain provisional for seven days after posting. Any participant may raise a reasoned technical objection during that period. The chairs would reopen discussion and record unresolved differences in the report where consensus remains out of reach.

## Chair Selection

Participants would choose and may replace their chairs. If five participants from distinct organizations request an election, the [chair election procedure in the W3C charter template](https://github.com/w3c/cg-charter/blob/gh-pages/CGCharter.md#chair-selection) would apply in consultation with the W3C Community Development Lead.

## Amendments to This Charter

The ordinary decision process covers editorial corrections. Substantive changes to goals, scope, deliverables, decision rules or amendment procedures require a 30-day vote and approval by at least two thirds of votes cast. An approved amendment takes effect on the later of its proposed effective date and seven days after announcement of the result.
