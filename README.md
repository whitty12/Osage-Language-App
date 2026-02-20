# Osage-Language-App
Iterating on the existing language app to work as a companion with the book Osage Language and Lifeways by Cameron Pratt, Stephanie Rapp, Marcia Haag and Dylan Herrick. It will iterate on existing functionality in the Osage Language App to better structure language tutorials. 

# Goals
- Provide seamless integration between web and phone applications
- Create structured lessons based on the grammar lessons provided in Osage Language and Lifeways
- Provide a vocabulary list in which users can create flashcard decks for study
- Provide quizzes to practice conjugational equivalents for English-Osage study
- Update the UI to adhere to modern best standard practices
- Provide accessibility features that might be absent or override other features in the original app
- Expand Osage tribal member access to learning beginner Osage if they live off the reservation and cannot attend in-person classes

# Architecture
This app will use React-Native elements to enable both a website and a phone application, so users can access language learning anywhere. CSS will use a combination of templates. Words will be taken from the old recordings on the original app and spliced into fragments as necessary, so the user is actually learning grammar and phonetics instead of phrases without understanding. 

# Tech Stack
- React-Native
- Typescript
- Node.js
- Express
- UI Library: React-Native-Paper
- Redux
- React-Navigation (?)
