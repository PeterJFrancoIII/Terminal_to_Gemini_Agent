# Terminal-to-Gemini Bridge

Control your system terminal using natural language. Run commands, manage files, and automate tasks just by asking in English.

> [!NOTE]
> **Shared Cognitive Memory Migration Notice:**  
> The Shared Cognitive Memory MCP specification, rules, and runtime have migrated to their own dedicated repository:  
> 👉 [**PeterJFrancoIII/Shared-Cognitive-Memory-for-Cross-Platform-AI-Conversations**](https://github.com/PeterJFrancoIII/Shared-Cognitive-Memory-for-Cross-Platform-AI-Conversations)  
> All cross-platform AI agents (Gemini, ChatGPT, Antigravity, Codex, Claude) must consult and cite the dedicated repository for shared memory architecture and governance.

## Setup

1. **Get an API Key**:
   * Go to [Google AI Studio](https://aistudio.google.com/app/apikey) and create a key.

2. **Run the App**:
   * **Windows**: Double-click `Launch_Windows.bat`
   * **macOS**: Double-click `Launch_macOS.command`
   * **Linux**: Run `./Launch_Linux.sh`

3. **Enter Key**:
   * Paste your API Key when prompted and click "Apply".

## How to Use

* **Type a Request**: "Find all large files not opened in the last month"
* **Review**: The app will show you the commands it wants to run.
* **Execute**: Commands run in your terminal. Risks are color-coded (Red = Dangerous, Green = Safe).

_For technical details and architecture, see [README_DEVELOPER.md](README_DEVELOPER.md)._
