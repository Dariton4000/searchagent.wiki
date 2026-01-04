# 0. Prerequisites

### Install Python 3.11

[python.org/downloads](https://www.python.org/downloads/)

__Check 'Add to path' during installation__

### Install uv
```
pip install uv
```
__Don't forget, you need to restart your terminal to get it to work__

Or if the pip install didn't work, follow the official documentation:

[docs.astral.sh/uv](https://docs.astral.sh/uv/getting-started/installation/#__tabbed_1_2)

# 1. Installation

If you encounter any issues, feel free to open up an issue on the issues page on this repository.

[Open up a new issue](https://github.com/Dariton4000/searchagent/issues/new)

## Method 1

Download the newest .exe from the release tab on the SearchAgent GitHub repo.

[Releases page](https://github.com/Dariton4000/searchagent/releases)

<img width="1151" height="536" alt="{2B9DB91A-91FA-49F7-B261-49A87D578D2C}" src="https://github.com/user-attachments/assets/7404fcde-005e-4d4c-8af0-3ad3f3204832" />

Simply __download__ the SearchAgent.exe and put it into an empty folder since it will create other files and folders around itself to work.

Then run the file by double clicking it.

If you are prompted by any blue Windows Defender window, click on Run Anyway. If you are unsure if SearchAgent is malware, be reassured—the entire project is open source and can be inspected by you and others.

It will create a .env next to it, in which you will need to configure the AI endpoint for it to work. Since this is the same for all methods of installation, we will be discussing it at the end. The folder should now look like this:
```
.env
SearchAgent.exe
```

## Method 2

Use this method if the first one __didn't work__ or you want to __contribute__ to the project.

Go to a parent directory into which you want the searchagent folder to be created in.

For this method you will need to have git installed. Git is a free and open source version control software, download it here:

[git-scm.com](https://git-scm.com/)

Afterwards download the repository with this command:
```
git clone https://github.com/Dariton4000/searchagent.git
```

Wait for it to clone, then enter the searchagent folder:
```
cd searchagent
```

Run the installation script:
```
install.bat
```

This will automatically set up the project.

Now run the start script:
```
start.bat
```

> **Note:** You can also run these .bat files by double clicking them in File Explorer.


## Setting up the .env

Now for the final step, configuring the .env.

The .env has multiple values.

This is how the unconfigured one will look like.

You can use AI models for free using a service like [LM-Studio](https://lmstudio.ai/), although I will not detail the installation of the software here. Refer to their official documentation here: [LM-Studio documentation](https://lmstudio.ai/docs/app)

If you want to use the LM-Studio local, free and private API, set the OPENAI_BASE_URL to equal http://127.0.0.1:1234/v1 or whatever you have configured in the program and set the variable OPENAI_MODEL to the model you have loaded in LM-Studio. It is important to load a model with sufficient tool calling abilities and a context length of at least 100k tokens. I recommend models like Qwen3-next-80b, or the GPT-OSS family, as they do support the reasoning effort variable. Models that don't support it simply ignore it. Please note that depending on the time after this was written, the best model for the task will have changed—please do a bit of research on your own. No API key will be needed, altough the program still demands one, simply set it to whatever you like, like 'test'.


To use the program with OpenAI models like gpt-5-mini, head over to [platform.openai.com](https://platform.openai.com/) and create your account.
Then create an API key and set it in the .env.


***
**IMPORTANT: the OpenAI method is __NOT__ free, although, depending on the model, it will only cost a few cents when using models like gpt-5-mini**

***
```
# OpenAI API key (required)
OPENAI_API_KEY=

# Optional: model name (default: gpt-5-mini)
OPENAI_MODEL=gpt-5-mini

# Optional: low | medium | high (default: medium)
OPENAI_REASONING_EFFORT=medium

# Optional: custom OpenAI-compatible endpoint (leave blank for default)
OPENAI_BASE_URL=
```

After configuring your .env, simply save it and start the program again.