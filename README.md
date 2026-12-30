# Algorithms & Data Structures Analysis Documents
This collection features my (Jacob Groneman) operations evaluations & runtimes testing analyses for Algorithms & Data Structures I implemented for a certain class's coursework. 

Though the implementations are purposely omitted from this repository in thwarting student plagiarism (probably a moot point due to advances in AI), the documents serve as a reference to my knowledge regarding essential programming structures alongside my writing abilities in communicating computational designs.

## Final Project - Markov Chain Predictive Language Model
The final assignment demonstrates comprehension in the overall course topics. The resulting application is a Markov Chain-styled Predictive Language Model. It is included in this repository inside the "Comprehensive Project - Markov Chain Predictive Language Model" .zip folder.

#### How to Run
1. Download the .zip folder & extract its contents where you want.

2. Compile the Java files using a terminal in the extracted folder with:
```powershell
javac -d . Model.java TextGenerator.java
```

The -d . tells Java to place the compiled classes in the appropriate package directory (comprehensive).

3. Run the application:

The four arguments are

| Argument | Description | Example |
|---|---|---|
| `args[0]` | Training text file path | `training.txt` |
| `args[1]` | Starting/seed word | `the` |
| `args[2]` | Number of words (`k`) | `100` |
| `args[3]` | Output type | `random` |

example:
```powershell
java comprehensive.TextGenerator "Text Input Resources/Murasaki Shikibu-A Wreath of Cloud.txt" "I" 100 "random"
```

Other generation modes:

```powershell
java comprehensive.TextGenerator "Text Input Resources/Murasaki Shikibu-A Wreath of Cloud.txt" "the" 5 "probable"
```

```powershell
java comprehensive.TextGenerator "Text Input Resources/Murasaki Shikibu-A Wreath of Cloud.txt" "experience" 100 "deterministic"
```

```powershell
java comprehensive.TextGenerator "Text Input Resources/Murasaki Shikibu-A Wreath of Cloud.txt" "a" 100 "random"
```

Important: Both Java files declare package comprehensive;, so Java expects them to belong to the comprehensive package even though they're physically sitting in the project root. The javac -d . command handles that when compiling.

Please enjoy the analysis documents & comprehensive project.
