Code review of [https://github.com/hcarlsso/english2piglatin/commits/master](https://github.com/hcarlsso/english2piglatin/commits/master):

- The code was easy to download and run
- However, the README does not state the dependencies (e.g. python installed) of the product
- It worked as expected
- It does not support special characters like "!?,", questionmark is already mentioned in issues.
- The unit test has good coverage but contains some faulty translations. Most of the words starting with vowels in the test sentences have incorrect test phrase.
- The unit test failed (1 failure)
- It crashes when single consonant is followed by special character, for example "T!".

Improvements on fork:
- We updated the README.md file fixing a small typo.
- Proposed a change to handle some special characters.
- Fixed issue with single consonant followed by special character.