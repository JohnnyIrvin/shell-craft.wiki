Shell Craft is a powerful tool for generating shell scripts. It supports many different prompt options, which can be used to specify the language or template of the generated script. In this guide, we will discuss how to use Shell Craft with different prompt options.

# Prompt Options

Shell Craft supports many different `--prompt` options. We have organized them into categories here only to aid in reference usage.

| Category      | Name                                                                  | Argument Value    |
|---------------|-----------------------------------------------------------------------|-------------------|
| Language      | [Bash](https://www.gnu.org/software/bash/)                            | `bash`            |
| Language      | [PowerShell](https://learn.microsoft.com/en-us/powershell/)           | `powershell`      |
| Language      | [Python](https://www.python.org/)                                     | `python`          |
| Language      | [C](https://en.wikipedia.org/wiki/C_(programming_language))           | `c`               |
| Language      | [C#](https://learn.microsoft.com/en-us/dotnet/csharp/)                | `c_sharp`         |
| Language      | [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | `javascript`      |
| Language      | [Java](https://dev.java/)                                             | `java`            |
| Language      | [Go](https://go.dev/)                                                 | `go`              |
| Template      | Bug Report                                                            | `bug_report`      |
| Template      | Feature Request                                                       | `feature_request` |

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

## C#

```
shell-craft --prompt c_sharp A list of all prime numbers between x, and y.
List<int> GetPrimesInRange(int x, int y)
{
    List<int> primes = new List<int>();

    for (int i = x; i <= y; i++)
    {
        bool isPrime = true;
        for (int j = 2; j <= Math.Sqrt(i); j++)
        {
            if (i % j == 0)
            {
                isPrime = false;
                break;
            }
        }

        if (isPrime && i > 1)
        {
            primes.Add(i);
        }
    }

    return primes;
}
```

The generated code is a C# function called GetPrimesInRange that takes two integers x and y as input and returns a list of all prime numbers between x and y.

The implementation of GetPrimesInRange uses a nested loop to check if each number in the range is prime. The outer loop iterates over all integers between x and y, while the inner loop checks if each number is divisible by any number between 2 and the square root of the number being checked. If the number is not divisible by any of these numbers and is greater than 1, it is considered prime and added to the list of primes.

To summarize, the generated C# code takes two integers as input and returns a list of all prime numbers between those integers. The implementation checks each number in the input range to determine if it is prime using a nested loop.

## JavaScript

```
shell-craft --prompt javascript A state machine of a traffic light.
let currentState = "green";

function changeState() {
  if (currentState === "green") {
    currentState = "yellow";
  } else if (currentState === "yellow") {
    currentState = "red";
  } else {
    currentState = "green";
  }
}

setInterval(changeState, 3000);
```

The generated code is a JavaScript implementation of a state machine for a traffic light.

The implementation uses a variable called currentState to keep track of the current state of the traffic light. The initial state is set to "green". The changeState() function is defined to update the currentState variable based on the current state. If the current state is "green", the next state is "yellow". If the current state is "yellow", the next state is "red". If the current state is "red", the next state is "green". This logic creates a loop that simulates the changing of the traffic light states.

The implementation uses the setInterval() method to repeatedly call the changeState() function every 3000 milliseconds (3 seconds). This causes the traffic light to change states every 3 seconds, as if it were a real traffic light.

## Java

```
shell-craft --prompt java Repository for blog posts. Class for blog and posts.
public class Blog {
 
   List<Post> posts;
 
   public void addPost(Post post) {
      posts.add(post);
   }
 
   public List<Post> getPosts() {
      return posts;
   }
}
 
public class Post {
 
   String title;
   String content;
 
   public Post(String title, String content) {
      this.title = title;
      this.content = content;
   }
 
   public String getTitle() {
      return title;
   }
 
   public String getContent() {
      return content;
   }
}
```

The generated code is a Java implementation of a simple blog and post repository.

The implementation defines two classes: Blog and Post. The Blog class contains a list of Post objects and two methods: addPost() and getPosts(). The addPost() method takes a Post object as input and adds it to the list of posts. The getPosts() method returns the list of posts.

The Post class represents a single blog post and contains two fields: title and content. The Post class also has a constructor that takes a title and content as input and initializes the corresponding fields. The Post class also provides getters for the title and content fields.

Together, these classes provide a basic repository for storing and retrieving blog posts. The Blog class manages a list of Post objects and provides methods for adding and retrieving posts, while the Post class represents a single blog post with a title and content.

To summarize, the generated Java code provides a simple implementation of a blog and post repository. The Blog class manages a list of Post objects and provides methods for adding and retrieving posts, while the Post class represents a single blog post with a title and content.

## Feature Request

Executing:
```sh
shell_craft --prompt feature_request "add an icon that shows the total test coverage"
```

Returns Markdown:
```markdown
---

name: Add Total Test Coverage Icon
about: Add an icon that shows the total test coverage
labels: Enhancement

---

**Is your feature request related to a problem? Please describe.**
There is currently no easy way to visualize the total test coverage for a project.

**Describe the solution you'd like**
I would like to have an icon on the project dashboard that, when clicked, displays the total test coverage for the project. This will allow developers to easily monitor and improve the overall test coverage for the project.

**Describe alternatives you've considered**
As an alternative, I have considered adding the total test coverage to the project README file. However, this solution would not be as easily accessible as an icon on the project dashboard.
```

The generated issue starts with a YAML front matter block, which is a metadata section in markdown files. In this block, the name of the issue is set to "Add Total Test Coverage Icon", the about section describes the feature request as "Add an icon that shows the total test coverage", and the label for the issue is set to "Enhancement".

The body of the issue contains the following sections:

* **Is your feature request related to a problem? Please describe. **This section prompts the user to describe the problem that the feature request aims to solve. In this case, the problem is that there is currently no easy way to visualize the total test coverage for a project.

* **Describe the solution you'd like** This section prompts the user to describe the proposed solution to the problem. In this case, the proposed solution is to add an icon on the project dashboard that, when clicked, displays the total test coverage for the project. This will allow developers to easily monitor and improve the overall test coverage for the project.

* **Describe alternatives you've considered** This section prompts the user to describe any alternative solutions they have considered. In this case, the alternative considered is to add the total test coverage to the project README file. However, this solution would not be as easily accessible as an icon on the project dashboard.

Overall, the "feature_request" command in Shell Craft allows users to quickly and easily create formatted feature request issues in GitHub. This can be a useful tool for developers who want to efficiently communicate their ideas and suggestions for improving their projects.

# Programming Language Specific

Programming language prompts have additional sub commands to allow for refactoring, documenting, and testing of existing code.

## Refactoring existing code
```bash
cat my_code.py | python -m shell_craft --prompt python --refactor
```

## Documenting existing code
```bash
cat my_code.py | python -m shell_craft --prompt python --document
```

## Generating tests
```bash
cat my_code.py | python -m shell_craft --prompt python --test
```

# Conclusion

In this guide, we have learned how to use Shell Craft with different prompt options. We have discussed the different categories of prompt options, including Language and Template, and how to use the **\`--prompt\`**  option to specify the desired option. By using Shell Craft with different prompt options, we can easily generate shell scripts that meet our specific needs.