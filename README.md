<div align="center">

# Trivia · JavaScript

![JavaScript](https://img.shields.io/badge/JavaScript-725700?style=flat-square) ![Jquery](https://img.shields.io/badge/Jquery-343F50?style=flat-square) ![Bootstrap](https://img.shields.io/badge/Bootstrap-485767?style=flat-square)

**A browser quiz with selectable categories, three difficulty levels and a choice of multiple-choice or true-or-false questions.**

[Game page](Java_script/Game/trivia/index.html) · [Quiz logic](Java_script/Game/trivia/Script.js)

</div>

## Play locally

The game lives in [Java_script/Game/trivia](Java_script/Game/trivia/). From the repository root, use Python 3 to serve just that directory.

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory Java_script/Game/trivia
```

1. Open [the local quiz](http://127.0.0.1:8000/).
2. Pick a category, enter a question count and choose **easy**, **medium** or **hard**.
3. Select **Multiple Choice** or **True / False** and press **start**.

The page loads its libraries from external CDNs and fetches questions from Open Trivia DB. An internet connection is required. No package installation or application server is needed.

## Follow a round

| Stage | Function in [Script.js](Java_script/Game/trivia/Script.js) | Responsibility |
| --- | --- | --- |
| Setup | `getCategories` | Populate the category selector |
| Start | `start` and `getQuestion` | Read the form and request a question set |
| Display | `innerQuestion` and `innerAnswers` | Render the current prompt and answers |
| Score | `game` | Track the score, remaining hearts and end of the round |

A round starts with **three hearts**. The scoring branch adds **10 points** for a correct answer. A useful edge case to study is the last question, where the game checks its end condition before applying a score.
