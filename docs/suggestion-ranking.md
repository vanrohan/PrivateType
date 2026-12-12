# Suggestion ranking

The keyboard keeps the typed word first. The highest score determines the first alternative.
The same function ranks dictionary results and later model results.

## While you type

- Each candidate receives one input score. A prefix match uses the completion score even if spelling also finds it.
- The score uses dictionary order, active language, phrase counts, and learned words and pairs.
- A missing apostrophe receives extra weight. One spelling edit costs less than two edits.
- A short prefix with local completions reduces the rank of suggestions that remove a letter.
- Two valid fragments alone give little evidence for a missing space.
  A known or learned phrase gives stronger evidence.
- The optional model supplies an ordered list. A foreign candidate does not change the model weight for other candidates.
- A tap near a key boundary can support a one-letter substitution.
  The taps must match the word and the current key frames.
  Private typing, disabled learning, and fields that block correction exclude this signal.

The second alternative can show a different type of suggestion when the scores are close.
Automatic replacement uses separate checks.

## After a space

The keyboard uses the preceding words, phrase counts, and learned pairs.
With a model, repeated pairs gain weight gradually. The keyboard limits their influence.
The default dictionary build works without model files.

## Test Case Review

The simulator tests cover short prefixes, missing letters, language changes, learned pairs, and taps near key boundaries.
The narrow row test checks "Is there any mentin" before and after a model update.
It selects "mention" and checks the resulting text.

The ranking test uses 30 fixed prompts. It checks the first alternative for 87 prefixes and 58 missing letters.
It counts an omission that also produces a prefix only once per prompt.
The results detect regressions in these samples. They do not measure typing speed or general accuracy.

```sh
python3 scripts/run_simulator_tests.py -configuration Release -only-testing:KeyboardCoreTests/MultilingualSpellingTests/testEnglishRankingAcrossPrefixesAndMissingLetters
```
