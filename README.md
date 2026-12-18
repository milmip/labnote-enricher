# labnote-enricher

A conversational Mistral agent (Agents SDK) placed at the start of a lab-notebook chain.

It takes a raw voice transcript of a lab session (plus optional phone photos and `.ods`
spreadsheets), and produces an enriched text file ready for the next agent that writes the
clean lab notebook:

- incomplete sentences are reformulated;
- comments are added, prefixed with `#`;
- photos and spreadsheets are linked by filename at the right moment;
- off-topic digressions are filtered out;
- transcription errors are interpolated from context, or asked about;
- missing information and missing photos are flagged with questions to the user.

The agent runs with a `MistralSandbox` and a vision-capable model, and is deployed as a
Mistral-managed deployment (`mistral agents deploy`). It is used from Vibe (Vibe Code Web,
`mistral agents chat labnote-enricher`, or the Session API).
