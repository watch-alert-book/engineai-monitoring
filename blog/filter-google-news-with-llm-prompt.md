# How to Filter Google News with an LLM Prompt (and a Fallback That Doesn't Need One)

Google News search feeds are noisy by design — the same query surfaces
opinion pieces, unrelated companies with similar names, and syndicated
reposts. Keyword filters alone either let too much through or miss
paraphrased coverage. An LLM classification step fixes that, but only if you
treat the LLM as unreliable infrastructure, not a trusted oracle.

## Cheap filtering before the LLM ever runs

Don't send every article to an LLM. In [`filters.py`](../filters.py), a
brand-presence check and a freshness check run first, for free:

```python
def brand_present(article, brands=("engineai", "engine ai", "engineai robotics")):
    blob = f"{article.get('title', '')} {article.get('summary', '')}".lower()
    return any(b.lower() in blob for b in brands)
```

Note the multiple brand spellings — a single substring check like
`"engineai" in text` misses "Engine AI" with a space. Only articles that
survive brand, freshness, and dedup checks become candidates for
classification, and even then a keyword heuristic (`keyword_score`) assigns
a first-pass `action` before any LLM call happens.

## Making the LLM response usable

LLMs don't reliably return clean JSON. They wrap it in markdown code fences,
add a sentence of preamble, or occasionally just chat. [`llm_client.py`](../llm_client.py)
handles this with a cascading parse:

```python
def parse_json_response(text):
    # 1. Try direct parse
    try:
        return json.loads(text)
    except json.JSONDecodeError:
        pass
    # 2. Strip ```json ... ``` fences
    cleaned = re.sub(r"```json\s*", "", text)
    cleaned = re.sub(r"```\s*", "", cleaned)
    try:
        return json.loads(cleaned)
    except json.JSONDecodeError:
        pass
    # 3. Extract the first {...} block
    match = re.search(r"\{.*\}", text, re.DOTALL)
    if match:
        try:
            return json.loads(match.group(0))
        except json.JSONDecodeError:
            pass
    raise ValueError(f"Konnte kein JSON extrahieren aus: {text[:200]}")
```

Paired with a strict system prompt ("Antworte AUSSCHLIESSLICH mit gültigem
JSON... Wenn du unsicher bist, setze confidence auf 0.0") this gets you
structured output from both cloud models and smaller local models that are
worse at instruction-following.

## The fallback matters more than the prompt

The part teams skip: what happens when the LLM call fails, times out, or
returns garbage that survives none of the three parse attempts?
`LLMClient.classify` never lets that propagate — it catches, logs, and falls
back to a pure keyword heuristic:

```python
def classify(self, content: str) -> dict:
    if self.provider == "none":
        return fallback_keyword_analysis(content)
    try:
        text = self._call_llm(content)
        result = parse_json_response(text)
        if not isinstance(result, dict):
            raise ValueError("Antwort ist kein Dict")
        if "is_ipo_related" not in result:
            raise ValueError("Pflichtfeld fehlt")
        return result
    except Exception as e:
        logging.error(f"LLM-Aufruf fehlgeschlagen: {e}, nutze Fallback")
        return fallback_keyword_analysis(content)
```

This means a provider outage, rate limit, or malformed response degrades
your monitoring to "keyword-only" instead of silently dropping the article
or crashing the whole run — critical for something running unattended on a
cron job.

## Prompt vs. pipeline

The prompt is one piece. The classification is only as good as what reaches
it (brand/freshness/dedup filters), and only as reliable as what happens
when it fails (JSON extraction + keyword fallback). The book **Watch & Alert**
covers the full design — provider-agnostic client, Ollama vs. cloud
tradeoffs, and the fallback architecture — in Chapter 9.
Full guide: [watch-and-alert.de](https://watch-and-alert.de).
