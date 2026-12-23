# Kazakh NLP Analyzer

**English** · [Русский](README.ru.md) · [Open in Streamlit](https://kazakh-nlp-analyzer-c4yl77bh8qp9msb8gx3xyx.streamlit.app/)

Explore sentiment and six emotion categories in Kazakh reviews. This educational app compares individual passages with the overall result, so a complaint inside an otherwise positive review stays visible.

[Review analysis](app.py) · [Extended mode](gemini_analysis.py) · [Font license](assets/font-license.txt)

## Try it

Choose **Пікірді талдау** (review analysis), paste a review of up to 3,000 characters and select **Талдау** (analyze). The first two examples are ready to copy.

## Examples

### A quiet reading room

> Бүгін кітапханаға бардым. Жаңа оқу залы өте жайлы, жарық әрі тыныш. Маған қатты ұнады, қуаныштымын!

The review praises a bright, quiet room. The app returned **Оң** (positive) and **Қуаныш** (joy).

![Kazakh library review with positive sentiment and joy](assets/screenshots/reading-room.jpg)

### A damaged delivery

> Тапсырысым кешікті. Қорабы жыртылған, ішіндегі шам да сынған. Қызмет көрсету өте нашар, ашулымын!

A late order arrives with a broken lamp. The result was **Теріс** (negative) and **Ашу** (anger). The 30% value is the positive sentiment score.

![A complaint classified as negative with anger as the leading emotion](assets/screenshots/broken-lamp.jpg)

### Two views of one service

A longer review praises the reading room and criticizes online reservations. The app returned **Аралас** (mixed) because two passages crossed opposite sentiment thresholds, even with an overall positive score of 76%.

![Long Kazakh review with joy in the first passage and anger in the second](assets/screenshots/mixed-review.jpg)

### Reading the scores

Joy leads at 72% across the long review. The second passage still shows anger. A short review can also return **Анықталмады** (undetermined) when the score falls between the thresholds.

![Six emotion scores for the mixed review](assets/screenshots/six-emotions.jpg)

### When the models disagree

The narrator hears a door slam and feels frightened. The emotion model picked **Қорқыныш** (fear), while the sentiment model returned **Оң** (positive). Read both outputs alongside the text.

![A fear example with a surprising positive sentiment label](assets/screenshots/fear.jpg)

## Limitations

These original synthetic examples illustrate behavior. Their scores do not measure accuracy. Review mode runs the classifiers on the app server. Extended mode sends text to an external Google Gemini service and requires server-side configuration. All examples here use review mode. Avoid sensitive input.

## Technology

| Technology | Role |
| --- | --- |
| Python · Streamlit · Altair | Collect input and display scores for six emotion categories. |
| scikit-learn · TF-IDF · logistic regression | Estimate positive sentiment for each passage. Thresholds determine the label. |
| PyTorch · Transformers · fine-tuned E5-small | Score joy, anger, sadness, fear, surprise and neutral tone. |
| Hugging Face Hub · joblib | Retrieve model artifacts and load the sentiment pipeline. |
| Google Gemini API · optional | Provide topic extraction and summaries for longer Kazakh or Russian texts in extended mode. |

## Run and deploy

Use Python 3.12 on Linux or WSL. The app imports the Unix `resource` module. In a virtual environment at the repository root, install [requirements.txt](requirements.txt) with `python -m pip install -r requirements.txt`.

For [Streamlit Community Cloud](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy), choose `ayobkz/kazakh-nlp-analyzer`, branch `main`, main file `app.py`. Enter the following top-level TOML settings in **Advanced settings → Secrets**. For local use, put them in `.streamlit/secrets.toml` and run `python -m streamlit run app.py`.

```toml
SENTIMENT_REPO_ID = "radiuuum/kazakh_nlp_sentiment_v2"
SENTIMENT_REVISION = "269b31c602b5a53923db140788a92ba36eb6f2bf"
```

Review mode requires `SENTIMENT_REPO_ID`. The optional `SENTIMENT_REVISION` defaults to `main`. The example pins a [public model revision](https://huggingface.co/radiuuum/kazakh_nlp_sentiment_v2/tree/269b31c602b5a53923db140788a92ba36eb6f2bf). Use only trusted joblib artifacts. [app.py](app.py) checks the scikit-learn version and SHA-256 against the model metadata, and pins the emotion model separately.

Only extended mode requires `GEMINI_API_KEY`. Set it privately in [Streamlit Secrets](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/secrets-management). The optional `GEMINI_MODEL` overrides the primary model defined in [gemini_analysis.py](gemini_analysis.py). Never commit credentials.
