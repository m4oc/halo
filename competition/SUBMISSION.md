# Submission

<!-- One page at most. This file says in words what submission.yaml says in fields, so keep the two in step:
update this file in the same commit as the manifest, and state no number here that the manifest does not hold. -->

## Track

- Track: opt-gpt-oss
- Model: openai/gpt-oss-20b
- Category (optimization tracks): tokenization
- Reference row (optimization tracks): gpt-oss-20b-tokenization-cpu16
- Best-use tracks: none
- Team lead: @m4oc
- Branch of the public fork that holds the final code: tokenize-fast
- Writeup: https://huggingface.co/spaces/m4oc/halo-tokenize-fast

## What changed and why

Halo's raw-text tokenize stage (`tokenize_dataset` in `halo/data/preprocessed/tokenization.py`) ran two
multi-process passes over the corpus. A row map tokenized one document per Python call and wrote a typed
sentinel row for each empty document. A rejection filter then read the whole tokenized output back to drop
those sentinels. On the pinned FineWeb-Edu sample, which holds no empty document, that filter read 100.7M
tokens to drop zero rows.

The text map is now batched (`build_text_batch_processor` in `halo/data/pipeline/text_rows.py`): one tokenizer
call per batch, the EOS appended per document, empty documents dropped inside the map, and the output features
pinned, since a batch of only empty documents would otherwise type no column. No filter pass follows. The
refusal of a split that lost every row and the drop report run on the map's row counts. The `input_ids` are
identical bit for bit: the kit's batch digests match on every launch. Chat and VLM tokenization are unchanged.

## Result

5,538,978.5 to 7,986,194.5 text-tokens/s, a gain of +44.18%, over the whole pinned sample (FineWeb-Edu
`sample-10BT`, gpt-oss-20b's tokenizer) on 16 pinned CPUs, 3 interleaved repeats per side after one
warm-up launch, every check passing (inputs, batch digests, cold launches, whole launch).

- whole sample: 5,538,978.5 to 7,986,194.5 text-tokens/s

The machine is a 16-vCPU VM whose speed drifts between runs. Two earlier full runs of the same change gave
1.545x and 1.346x, both outside noise.

## How to reproduce

```bash
python scripts/benchmarks/reference/compare.py measure gpt-oss-20b-tokenization-cpu16
```

CPU only, 16 CPUs; the machine's GPU is an RTX 6000 PRO, which the row does not use. About 1.5 minutes from an
empty scratch root and HF cache, downloads included. The full comparison is
`python scripts/benchmarks/reference/compare.py run gpt-oss-20b-tokenization-cpu16 --base f46dfdbb0bd1217101ed308fd449485d0602d01e`.

## What it builds on

Nothing beyond Halo itself.

## Limits

- Raw-text (`--mode text`) tokenization only. Chat and VLM bakes and training-time tokenization keep their map
  plus filter: their output columns vary per processor, so dropping rows inside their maps needs each
  processor's schema pinned.
- Most of the gain is the removed filter pass. With Halo's single-threaded tokenizer workers, batching alone
  saves about 8% of the map.
- On `gpt-oss-20b-data-processing-cpu16` the same change read +14% raw (4,981 to 5,691 rows/s), within the
  kit's noise margin on this machine, so it is not claimed.
- Not measured on other CPUs.

## Acknowledgment

<!-- Filled once per participant, after reading the Competition Terms and the README of this branch. -->

- Rules read and accepted by: @m4oc, 2026-12-02
