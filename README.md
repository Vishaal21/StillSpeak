# StillSpeak

**No voice. Still heard.**

*iQOO Builders Cup · HealthTech · Android prototype proposal*

Imagine sitting at dinner with your family. You silently mouth *Paani*. Your phone shows **Paani**. You confirm, and the phone says **“Paani.”**

StillSpeak will use the front camera and on-device AI to recognize words and short phrases from lip movements. The user decides what gets spoken. **Personalization changes how the phone recognizes your words. Your words stay yours.**

## Why we’re building it

Some people who have lost their voice can still form words with their lips. Typing can be tiring, especially when hand movement is limited. By the time someone finds a phrase on a screen, the conversation may have moved on.

We want to make it easier to join that conversation. Someone who mouths *Paani* should hear *Paani*. Someone who mouths *Mujhe paani chahiye* should hear the whole phrase, just as they formed it.

## How StillSpeak learns from each person

Two people can mouth the same word at different speeds or open their lips differently. StillSpeak will learn those patterns separately for each person.

1. **Choose a vocabulary.** Start with 10 everyday words or short phrases and aim to support up to 20 in the prototype. Each phrase is learned as a whole.
2. **Show the phone how you say each one.** The app displays a word or phrase. You silently mouth it five times. The prompt tells the app which words belong to each example. No microphone is needed.
3. **Capture the movement.** A shared, pretrained visual speech model turns each video into a set of numbers that describes how the mouth moved over time. This is called an *embedding*.
4. **Train a personal classifier.** A small model on the phone learns which patterns go with each word or phrase for that user. Only this personal model needs training. The shared model stays the same.

## What happens during a conversation?

| What the app sees | What the user can do |
| --- | --- |
| One strong match | Review the recognized words and tap to speak. |
| Two close matches | Choose the intended words or try again. |
| No clear match | Repeat the phrase or select it from the learned vocabulary. |

The phone speaks only after confirmation. It will read the selected words exactly, without expanding or translating them.

### Learning from a mistake

Suppose you mouth *Food* and the app suggests *Home*. You select *Food* and confirm. The phone says “Food.” With your permission, the app can use that corrected example to update your personal classifier.

If the app repeatedly mixes up the same pair, it will ask for a few extra examples of those two words. We’ll measure whether that reduces mistakes on new attempts.

## Offline by design

The Android prototype will process camera frames, train the personal classifier and recognize phrases on the phone. It will discard raw video after processing and keep the personal model and approved examples on the device. Speech playback will use an installed offline voice for the selected language.

## What we’ll demonstrate

With the phone in airplane mode, a participant will teach StillSpeak a small vocabulary, mouth a phrase again and confirm it for playback. We’ll also show how the app handles an uncertain match and learns from a correction.

| Question | How we’ll evaluate it |
| --- | --- |
| Does it recognize new attempts? | Start with 10 phrases. In a later session, try each five times in random order. Report correct first guesses, wrong guesses and uncertain results across all 50 attempts. |
| Does personalization help? | Compare recognition after one example and after five examples per phrase using the same set of new attempts. |
| Do corrections help? | Track how often the app confuses the same two words before and after extra examples, using fresh attempts each time. |
| Is it useful in conversation? | Compare the time and effort needed to speak a message using StillSpeak, typing and a saved phrase list. Ask participants which method they prefer. |

The first prototype will recognize only words and phrases the user has practiced. Recognizing entirely new sentences is a longer-term goal. The evaluation above is planned, and no accuracy results are available yet.
