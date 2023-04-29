Shell Craft is a powerful tool for generating shell scripts. It supports many different prompt options, which can be used to specify the language or template of the generated script. In this guide, we will discuss how to use Shell Craft with different prompt options.

# Prompt Options

Shell Craft supports many different prompt options. These options are organized into categories, which are listed below:

* Language: This category includes different programming languages, such as Bash, PowerShell, Python, C, C#, JavaScript, Java, and Go.
* Template: This category includes different templates, such as Bug Report and Feature Request.

When **\`--prompt\`** is not specified, Shell Craft will use bash unless PowerShell is used to call Shell Craft, in which case it will use powershell.

# Using Shell Craft with Different Prompt Options

To use Shell Craft with a different prompt option, you need to specify the **\`--prompt\`** option followed by the name of the option. For example, to use the Bash language prompt option, you would use the following command:

```bash
shell-craft --prompt bash "find all swp files and delete them if theyre not in use"
```

This command tells Shell Craft to use the Bash language prompt option and generates a shell script that finds all SWP files and deletes them if they are not in use.

You can use the same syntax to specify any of the other prompt options. For example, to use the Bug Report template prompt option, you would use the following command:

```bash
shell-craft --prompt bug_report "Application crashes when clicking the submit button"
```

This command tells Shell Craft to use the Bug Report template prompt option and generates a shell script that reports an application crash when clicking the submit button.

# Examples

Here are some examples of using Shell Craft with different prompt options:

## Bash

```bash
shell-craft --prompt bash "display the number of files in the current directory"
ls -1 | wc -l
```

This command tells Shell Craft to use the Bash language prompt option and generates a shell script that displays the number of files in the current directory. When executed, the script returns the number of files in the directory.

## Powershell

```powershell
shell-craft --prompt powershell "list all services on the local computer"
Get-Service
```

This command tells Shell Craft to use the PowerShell language prompt option and generates a Powershell script that lists all services on the local computer. When executed, the script returns a list of services.

## Python
```bash
shell-craft --prompt python "create a new file with some content"
with open('new_file.txt', 'w') as f:
    f.write('some content')
```

This command tells Shell Craft to use the Python language prompt option and generates a script that creates a new file with some content. When executed, the script creates a new file named "new_file.txt" with the text "some content".

## C
```bash
shell-craft --prompt c "generate a random number between 1 and 100"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(NULL));
    printf("%d\n", rand() % 100 + 1);
    return 0;
}
```

This command tells Shell Craft to use the C language prompt option and generates code that generates a random number between 1 and 100. When executed, the script returns a random number.

# Conclusion

In this guide, we have learned how to use Shell Craft with different prompt options. We have discussed the different categories of prompt options, including Language and Template, and how to use the **\`--prompt\`**  option to specify the desired option. By using Shell Craft with different prompt options, we can easily generate shell scripts that meet our specific needs.