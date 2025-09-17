As of recently ADAC supports AI domain name generation (currently only via NameStudio). This means end-users can provide ADAC with descriptions, ideas or keywords and ADAC will use AI to generate domain names relevant to the description and keywords.

## How can I enable AI prompts?
1. Make sure the NameStudio suggestion tool is enabled
2. Check "Enable AI prompts"
3. Save your settings and publish changes on the home page.

<img alt="image" src="https://github.com/user-attachments/assets/0d6b8ab4-db77-443f-8a1a-6cd30054dc3d" />

## How can I leverage this in my existing ADAC implementation?
Your existing implementation most likely uses a HTML `<input>` element to capture the user's input. It is recommended to switch to a HTML `<textarea>` element when you want to support AI prompts.

A basic implementation of ADAC usually uses a debounced input event to start looking for domain names whenever the user starts typing. It is recommended that you switch this off if you just want to support AI prompts. For a hybrid solution you can opt for a higher debounce time and cancel that debounce once a prompt is detected. **ADAC backend assumes prompts have at least two spaces in the input.**

Furthermore, a new function (`getSuggestions()`) has been introduced in [`2.0.0`](https://github.com/realtimeregister/adac-api-client/releases/tag/2.0.0). This function is specifically added to support AI-prompts. All suggestion responses will still flow through `onSuggestion()`. When ADAC is done generating suggestions, the `onDone()` hook will be called. 

