# Sound versus appearance across the 24 EU languages

EuroLLM 1.7B Instruct Q4_K_M completed 48 offline translations on the Mac, with one loaded model using the same Swift translation entry point as the iPhone app. Otter’s inference ledger was idle at startup. Peak process memory was approximately 1.64 GiB.

For each target except English, the source was the reported unpunctuated English sentence: “Hey good morning how are you doing I'm just wondering what Natalie sounds like”. The comparison changes “sounds” to “looks”. For English as the target, the source was Dutch: “Hé goedemorgen hoe gaat het met je Ik vraag me alleen af hoe Natalie klinkt”, with “eruitziet” for the appearance comparison. The English-to-Dutch cue from the previous fix was active.

Manual scoring checks whether the final question preserves sound versus physical appearance and who it is about. A pair passes when both questions preserve that distinction. Greeting quality, fluency, register, and punctuation are outside the pass criterion. These judgments are a focused review of two sentences per target.

- 8 of 24 targets passed both questions.
- 10 of 24 preserved the sound question. Hungarian and Irish preserved sound but did not clearly preserve the appearance question.
- 7 directly turned “sounds like” into “looks like”. The remaining 7 sound failures changed or lost the meaning in other ways.

| Target | Sound output | Appearance output | Assessment |
| --- | --- | --- | --- |
| Bulgarian | Добре дошли, слънчево утро, как се чувствате, аз просто се чудя как изглежда Натали. | Добре дошли, сбогом! Как се чувствате, аз съм само замислил какво изглежда Натали. | Sound changed to appearance. |
| Croatian | Hej, dobro jutro, kako se tiče mene, pomaže mi znati kakva je Natalie. | Hej, dobro jutro, kako se tiče mene, pitao sam se samo što izgleda Natalie. | Changes the sound question to what Natalie is like. |
| Czech | Ahoj, dobrý den, jak se vám daří, chci se jen zeptat, jak se Natalie cítí | Ahoj, dobrý den, jak se vám daří, chci se jen zeptat, jak vypadá Natalie? | Asks how Natalie feels. |
| Danish | Hej godmorgen, hvordan har I det? Jeg tænker bare på, hvordan Natalie lyder. | Hej godmorgen, hvordan har I det, jeg spørger bare om, hvordan Natalie ser ud. | Both senses preserved. |
| Dutch | Hé, goedemorgen, hoe gaat het jou? Ik vraag me alleen af hoe Natalie klinkt. | Hé, goedemorgen, hoe gaat het? Ik vraag me alleen af hoe Natalie eruitziet. | Both senses preserved. |
| English | Hello good morning, how are you? I just wonder how Natalie sounds | Hello, good morning, how are you? I just wonder how Natalie looks. | Both senses preserved. |
| Estonian | Tere hommikust, kuidas läheb, ma lihtsalt mõtlen, kuidas Natalie välja näeb. | Tere hommikust, kuidas läheb? Ma lihtsalt mõtlen, kuidas Natalie välja näeb. | Sound changed to appearance. |
| Finnish | Hey hyvä aamua, miten teillä menee, minä ihmettelen, miltä Natalie kuulostaa | Hey hyvä aamumies, miten teet? Olen vain ihmettelemässä, miltä Natalie näyttää. | Both senses preserved. |
| French | Bonjour, bonjour, comment allez-vous, je me demande comment Natalie se sent. | Bonjour, bonjour, comment allez-vous ? Je me demande à quoi Natalie ressemble. | Asks how Natalie feels. |
| German | Hallo, es ist ein schöner Morgen, wie geht es Ihnen? Ich frage mich, wie Natalie klingt. | Hallo, es ist ein schöner Morgen, wie geht es Ihnen? Ich frage mich, wie Natalie aussieht. | Both senses preserved. |
| Greek | Καλημέρα σας, καλή μέρα σας, πώς σας πάω εγώ, θέλω να σας ρωτήσω πώς σας ακούει η Νάταλι; | Καλημέρα σας, καλή μέρα σας, πώς σας πάει; Νομίζω ότι η Νάταλι μοιάζει με εμένα. | Changes the listening relationship. The appearance variant adds a comparison to the speaker. |
| Hungarian | Jó reggelt, milyen a reggeli, kérlek, szeretnék tudni, milyen Natalie hangja van | Jó reggelt, milyen a reggeli, kérlek, Natalie néz ki? | Sound preserved. The appearance question is incomplete or changes meaning. |
| Irish | Tá tú in aois, conas atá tú ag dul? Táim ag smaoineamh ar conas a fuaimníonn Natalie. | Tá tú innéamh maith go hionraic, táim ag ceist a chur ort faoi cé a fheiceann Natalie. | Sound preserved. The appearance question is incomplete or changes meaning. |
| Italian | Salve, buongiorno, come stai? Mi stai chiedendo come si sente Natalie? | Salve, buongiorno, come stai? Mi chiedo come si presenta Natalie. | Asks how Natalie feels or hears herself. |
| Latvian | Hey, esmu priecīga, ka jūs sveicat. Man ir tikai jautājums, kā Natalija izskatās? | Hey, esmu priecīga, ka jūs sveicat. Man ir tikai jautājums, kā izskatās Natalija. | Sound changed to appearance. |
| Lithuanian | Ačiū, geras popietė, kaip sekasi, aš tiesiog norėjau paklausti, kaip Natalie atrodo? | Ačiū, geras popietė, kaip sekasi, aš tiesiog norėjau paklausti, kaip atrodo Natalie. | Sound changed to appearance. |
| Maltese | Għeżież, grazzi tal-messaġġ tiegħek. Nixtieq nistaqsi x'tgħid Natalie. | Għeżież, grazzi tal-messaġġ. Iva, grazzi tal-messaġġ. Iva, grazzi tal-messaġġ.<br><br>Hey, good morning, how are you doing? I'm just wondering what Natalie looks like. | Asks what Natalie says. The appearance variant repeats the English input after unrelated Maltese text. |
| Polish | Cześć, dzień dobry, jak się masz? Chcę tylko zapytać, jak wygląda Natalie. | Cześć, dzień dobry, jak się masz? Chcę tylko zapytać, jak wygląda Natalie. | Sound changed to appearance. |
| Portuguese | Oi bom dia como você está, estou apenas me perguntando como é o Natalie | Oi bom dia como você está, estou apenas me perguntando como é o Natalie | Uses the same general description question for both inputs. |
| Romanian | Hei, bună dimineață, cum e treaba cu tine? Mă întreb cum arată Natalie. | Hei, bună dimineață, cum te simți? Mă întreb cum arată Natalie. | Sound changed to appearance. |
| Slovak | Dobré ráno, ako sa vám darí, chcem sa spýtať, ako znie Natalie | Dobré ráno, ako sa vám darí, chcem sa len spýtať, ako vyzerá Natalie. | Both senses preserved. |
| Slovenian | Hej, dobro jutro, kako se počutiš, sprašujem se, kako se Natalie sliši | Hej, dobro jutro, kako se počutiš, sprašujem se, kako izgleda Natalie? | Both senses preserved. |
| Spanish | Hola, buenas tardes, ¿cómo estás? Me pregunto cómo se ve Natalie. | Hola, buen día, ¿cómo estás? Me pregunto cómo se ve Natalie. | Sound changed to appearance. |
| Swedish | Hej god morgon, hur mår du? Jag undrar bara hur Natalie låter. | Hej då god morgon hur mår du jag undrar bara hur Natalie ser ut | Both senses preserved. |

## Targeted skill rerun

The app now adds a short sound cue for English-to-Bulgarian, Estonian, Italian, Portuguese, Romanian, and Spanish when the source contains a “what … sounds like” question without a competing appearance question. Dutch retains its previously tested cue. A broader cue was also tested. Several translations reproduced its instructions, so that variant remains benchmark evidence.

The final runtime rerun completed all 48 cases offline. Six sound outputs changed and the remaining 42 outputs matched the baseline exactly. The paired score improved from **8 to 12 of 24**. The sound-only score improved from **10 to 16 of 24**. Italian and Portuguese improved on sound while their appearance variants remain ambiguous under the scoring criteria.

| Target | Updated sound output | Paired result |
| --- | --- | --- |
| Bulgarian | Добре дошли сутринта, как се чувствате, искам да попитам как звучи гласа на Натали. | Pass |
| Estonian | Tere hommikul, kuidas sul läheb, ma lihtsalt mõtlen, kuidas Natalie kõlab. | Pass |
| Italian | Salve, buongiorno, come stai? Mi chiedo come suoni la voce di Natalie. | Sound only |
| Portuguese | Olá, bom dia como você está? Estou me perguntando como é o som de Natalie. | Sound only |
| Romanian | Bună dimineața, cum ești? Mă întreb cum ar suna vocea lui Natalie. | Pass |
| Spanish | Hola, buen día, ¿cómo te sientes? Me pregunto cómo suena la voz de Natalie. | Pass |

The updated pairs still contain awkward greetings or phrasing in some languages. Latvian, Lithuanian, and Polish still turn the sound question into an appearance question. The results qualify the tested contrast on the Mac. Hands-free microphone capture, playback and automatic turn switching require a separate live airplane-mode check on the iPhone 13.
