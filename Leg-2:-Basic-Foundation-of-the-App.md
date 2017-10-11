# Wireframes:

[Interactive Prototype](https://marvelapp.com/2iccajd)

## Home Screen:

This is the first screen user will see. They can start studying by pressing "Study Vocabulary", browse all the flashcards by pressing "Card Browser", and go to settings by pressing "Settings".

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/1_Home%20Screen.png" align="middle">

## Study:

Before user start studying the flashcard, they can see how many cards are due today, how many cards they have learned, and how many cards are left to learn.

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/2_Study.png" align="middle">

## Card Browser:
In Card Browser, user can browse all the cards, and also search of a word.

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/3_Card%20Browser.png" align="middle">

## Settings:
In Settings, user can set their preference of New cards/day, Maximum Review cards/day, Select card type, and view tutorial.

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/4_Settings.png" align="middle">

## Word card:

For 'Word card', user have to read the word on its front and recall its meaning, and press 'SHOW ANSWER' to read its meaning along with other learning aids on its back and verify your answer. User can now enter your confidence level for the word by pressing any one of three 'rating' buttons.

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/5_Word_card.png" align="middle">

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/5_Word_card2.png" align="middle">

## MCQ card:

For 'MCQ card', user will be shown meaning along with picture and a four choices of words. User have to type the correct choice corresponding to their answer, and press 'SHOW ANSWER' button on your keyboard to see the correct option and verify the answer. User can now enter your confidence level for the word by pressing any one of three 'rating' buttons.

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/6_MCQ_card.png" align="middle">

## Meaning card:

For 'Meaning card', user have to read the meaning along with picture and type the word for it, and press 'SHOW ANSWER' button on your keyboard to see the correct word and verify the answer. User can now enter your confidence level for the word by pressing any one of three 'rating' buttons.

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/7_Meaning_card.png" align="middle">

# Architecture of the Platform

## Vocabulary database:

The information about the vocabularies like word, meaning, example, image links, synonyms, antonyms, will be stored locally in [SQLite](https://developer.android.com/training/basics/data-storage/databases.html) database.

## Word pronunciation:

To create sound file of words, [TextToSpeech](https://developer.android.com/reference/android/speech/tts/TextToSpeech.html) will be used, which is a class in android.

## Images:

Storing images locally in mobile could take a lot of space, so images will be stored in Google Drive and displayed on cards using [Glide](https://github.com/bumptech/glide) API.

## State diagram:

The architecture of the is pretty straightforward. It will use Glide to display images form the interned and Google Cloud Translation API to language translation. Most of the architecture is standalone, and here is the top-level state diagram of the system:

<img src="https://github.com/gtatiya/FlashVocab/blob/experimental/docs/leg2/Architecture%20of%20the%20Platform.png" align="middle">

# List of third-party APIs

* [Glide](https://github.com/bumptech/glide): For fetching, decoding, and displaying video stills, images, and animated GIFs.
* [Google Cloud Translation API](https://cloud.google.com/translate/): Cloud Translation API provides a simple programmatic interface for translating an arbitrary string into any supported language using state-of-the-art Neural Machine Translation.
