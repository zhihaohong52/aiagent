# AI Agent - Gemini-Powered Code Assistant

A sophisticated AI coding agent that leverages Google's Gemini 2.5 Flash model with function calling capabilities to interact with and manipulate files in a sandboxed working directory. The agent can autonomously list files, read contents, execute Python scripts, and write files based on natural language instructions.

## 🎯 Overview

This project demonstrates an agentic AI system that can:
- Understand natural language requests about code and files
- Plan and execute multi-step operations using function calls
- Interact with a sandboxed file system securely
- Execute Python scripts and capture their output
- Iteratively solve problems with up to 20 reasoning steps

The agent uses Google's Gemini API with function calling to provide a safe, controlled environment for AI-assisted code operations within a designated working directory.

## 🏗️ Architecture

### Core Components

#### 1. **Main Entry Point** ([main.py](main.py))
- Command-line interface for user interaction
- Manages the conversation loop with Gemini API
- Handles iterative function calling (up to `MAX_ITERS` iterations)
- Provides verbose mode for debugging token usage and function calls
- Orchestrates message history and response processing

#### 2. **Function Call Router** ([call_function.py](call_function.py))
- Maps function names to their implementations
- Automatically injects the working directory for security
- Provides unified error handling and logging
- Returns structured responses compatible with Gemini's function calling format

#### 3. **Configuration** ([config.py](config.py))
- `MAX_CHARS`: Maximum characters to read from files (10,000)
- `WORKING_DIR`: Sandboxed directory for all operations (`./calculator`)
- `MAX_ITERS`: Maximum reasoning iterations (20)

#### 4. **System Prompt** ([prompts.py](prompts.py))
- Defines the agent's capabilities and behavior
- Instructs the model to use relative paths
- Explains available operations to the AI

### Available Functions

The agent has access to four core functions, all sandboxed to the working directory:

#### 1. **get_files_info** ([functions/get_files_info.py](functions/get_files_info.py))
```python
get_files_info(directory=".")
```
Lists files in a directory with metadata:
- File size in bytes
- Directory status (is_dir flag)
- Prevents directory traversal attacks
- Returns formatted list of all entries

#### 2. **get_file_content** ([functions/get_file_content.py](functions/get_file_content.py))
```python
get_file_content(file_path)
```
Reads file contents safely:
- Returns up to `MAX_CHARS` characters
- Truncates with indicator if file is too large
- Validates path is within working directory
- Handles binary files gracefully with error messages

#### 3. **run_python_file** ([functions/run_python_file.py](functions/run_python_file.py))
```python
run_python_file(file_path, args=None)
```
Executes Python scripts:
- Runs with optional command-line arguments
- 30-second timeout for safety
- Captures both stdout and stderr
- Returns exit code and full output
- Only allows `.py` files

#### 4. **write_file** ([functions/write_file.py](functions/write_file.py))
```python
write_file(file_path, content)
```
Creates or overwrites files:
- Automatically creates parent directories
- Validates path is within working directory
- Returns character count confirmation
- Prevents writing to directories

### Security Features

All functions implement path validation to prevent:
- **Directory Traversal**: Using `os.path.commonpath()` to ensure paths stay within `WORKING_DIR`
- **Absolute Path Injection**: Converting to absolute paths and normalizing
- **Symlink Attacks**: Checking actual file locations after path resolution

## 📁 Example Project: Calculator

The repository includes a complete calculator application in the `calculator/` directory as a demonstration target for the AI agent:

### Calculator Structure
```
calculator/
├── main.py              # Entry point and CLI
├── tests.py            # Test suite
├── lorem.txt           # Sample text file
└── pkg/
    ├── calculator.py   # Core calculator logic with operator precedence
    ├── render.py       # JSON output formatting
    └── morelorem.txt   # Additional sample file
```

### Calculator Features
- **Infix Expression Evaluation**: Parses space-separated expressions like `"3 + 5 * 2"`
- **Operator Precedence**: Correctly handles `+`, `-`, `*`, `/` with standard precedence
- **JSON Output**: Formats results as structured JSON
- **Error Handling**: Validates tokens and expression structure
- **Command-line Interface**: `python main.py "expression"`

Example usage:
```bash
python calculator/main.py "10 + 5 * 2"
# Output: {"expression": "10 + 5 * 2", "result": 20}
```

## 🚀 Getting Started

### Prerequisites

- Python 3.13 or higher
- Google Gemini API key

### Installation

1. **Clone the repository**:
```bash
git clone <repository-url>
cd aiagent
```

2. **Install dependencies**:
```bash
pip install -e .
# or
pip install google-genai==1.12.1 python-dotenv==1.1.0
```

3. **Set up environment variables**:
Create a `.env` file in the project root:
```bash
GEMINI_API_KEY=your_api_key_here
```

Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey).

### Basic Usage

Run the AI agent with a natural language prompt:

```bash
python main.py "List all files in the current directory"
```

Enable verbose output to see function calls and token usage:

```bash
python main.py "Read the main.py file" --verbose
```

### Example Interactions

**Listing Files:**
```bash
python main.py "What files are in the pkg directory?"
```

**Reading Code:**
```bash
python main.py "Show me the calculator implementation"
```

**Running Programs:**
```bash
python main.py "Run the calculator with the expression 15 * 3"
```

**Creating Files:**
```bash
python main.py "Create a file called hello.txt with the content 'Hello World'"
```

**Complex Tasks:**
```bash
python main.py "Find the calculator tests, run them, and fix any failures"
```

## 🧪 Testing

The repository includes test files for each function:

- [test_get_file_content.py](test_get_file_content.py) - Tests file reading with security checks
- [test_get_files_info.py](test_get_files_info.py) - Tests directory listing
- [test_run_python_file.py](test_run_python_file.py) - Tests Python script execution
- [test_write_file.py](test_write_file.py) - Tests file writing capabilities

Run individual tests:
```bash
python test_get_file_content.py
python test_run_python_file.py
```

## 🔧 Configuration

Modify [config.py](config.py) to adjust behavior:

```python
MAX_CHARS = 10000        # Max characters read from files
WORKING_DIR = "./calculator"  # Sandboxed directory
MAX_ITERS = 20          # Max AI reasoning iterations
```

To work with a different directory, change `WORKING_DIR` and restart the agent.

## 📊 How It Works

### Request Flow

1. **User Input**: User provides a natural language prompt
2. **Initial Call**: Prompt sent to Gemini with system instructions and available functions
3. **Function Planning**: AI decides which functions to call and in what order
4. **Function Execution**: Functions are called with security checks
5. **Result Integration**: Function results are added to conversation context
6. **Iteration**: Steps 3-5 repeat until final answer or `MAX_ITERS` reached
7. **Response**: Final text response presented to user

### Function Calling Loop

```python
for iteration in range(MAX_ITERS):
    response = gemini.generate_content(messages, tools=[functions])

    if no_function_calls:
        return response.text  # Final answer

    for function_call in response.function_calls:
        result = execute_function(function_call)
        messages.append(result)

    # Continue to next iteration
```

## 🛠️ Technical Details

### Dependencies

- **google-genai (1.12.1)**: Official Google Generative AI SDK
  - Model: `gemini-2.5-flash`
  - Features: Function calling, structured outputs
  - Configuration: System instructions, tool definitions

- **python-dotenv (1.1.0)**: Environment variable management
  - Loads `.env` file
  - Secure API key handling

### API Usage

The agent uses Gemini's function calling feature:
```python
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=messages,
    config=types.GenerateContentConfig(
        tools=[available_functions],
        system_instruction=system_prompt
    )
)
```

### Token Management

When using `--verbose` mode, you can monitor:
- **Prompt tokens**: Input + system prompt + function schemas + history
- **Response tokens**: Generated text + function call arguments
- Useful for tracking API usage and costs

## 🎓 Use Cases

This AI agent can be used for:

1. **Code Exploration**: Understanding unfamiliar codebases
2. **Automated Testing**: Finding and running test suites
3. **Debugging**: Analyzing code and identifying issues
4. **Code Generation**: Creating new files and functions
5. **Refactoring**: Reading, analyzing, and rewriting code
6. **Documentation**: Generating docs from source code
7. **Learning**: Interactive exploration of example projects

## 🚧 Limitations

- **Sandboxed**: Only operates within `WORKING_DIR`
- **Python Only**: Can only execute `.py` files
- **File Size**: Reads maximum `MAX_CHARS` (10KB) per file
- **Timeout**: Python execution limited to 30 seconds
- **Iterations**: Maximum `MAX_ITERS` (20) reasoning steps
- **No Installs**: Cannot install packages or modify Python environment
- **Text Files**: Optimized for text; binary files may cause issues

## 🔐 Security Considerations

The agent implements multiple security layers:

1. **Path Validation**: All file operations validated against `WORKING_DIR`
2. **No Shell Injection**: Uses subprocess with argument lists, not shell strings
3. **Timeout Protection**: 30-second limit on script execution
4. **Read-only Guarantees**: Functions cannot modify files outside designated operations
5. **No Network Access**: Python scripts run without network permissions (by convention)

**⚠️ Warning**: Always review generated code before running in production environments.

## 📝 Project Structure

```
aiagent/
├── main.py                      # CLI entry point and orchestration
├── call_function.py             # Function routing and execution
├── config.py                    # Configuration constants
├── prompts.py                   # System prompt definition
├── pyproject.toml              # Project metadata and dependencies
├── README.md                    # This file
│
├── functions/                   # Function implementations
│   ├── get_file_content.py     # File reading with security
│   ├── get_files_info.py       # Directory listing
│   ├── run_python_file.py      # Python script execution
│   └── write_file.py           # File writing
│
├── test_*.py                    # Unit tests for functions
│
└── calculator/                  # Example project
    ├── main.py                 # Calculator CLI
    ├── tests.py                # Calculator tests
    ├── lorem.txt               # Sample file
    └── pkg/
        ├── calculator.py       # Core logic
        ├── render.py           # Output formatting
        └── morelorem.txt       # Sample file
```

## 🤝 Contributing

To extend the agent with new capabilities:

1. **Add a new function** in `functions/` directory
2. **Define the schema** using `types.FunctionDeclaration`
3. **Register it** in [call_function.py](call_function.py):
   - Add to `function_map`
   - Add schema to `available_functions.function_declarations`
4. **Update** [prompts.py](prompts.py) to describe the new capability
5. **Test** with various prompts

## 📄 License

This project is open source. Please check the repository for license details.

## 🙏 Acknowledgments

- Built with [Google Gemini API](https://ai.google.dev/)
- Function calling pattern inspired by AI agent architectures
- Calculator example demonstrates agent's code understanding capabilities

## 📞 Support

For issues, questions, or contributions:
1. Check existing issues in the repository
2. Review the test files for usage examples
3. Run with `--verbose` flag for debugging
4. Ensure your `.env` file is properly configured

---

**Built with ❤️ using Google Gemini 2.5 Flash**