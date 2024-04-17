Welcome to the General-Development wiki!

## 2.1 Dyn Estate CODE STYLE:

Code style across the Dyn Estate development department is a requirement to improve readability, as well as code author changes.

## 2.2 CODE VERSIONING:

The Dyn Estate source code repository and code versioning tool is TFS/Git.
please refer to Git documentation for details.

All teams are required to use Git for a number of reasons:
* Develop automated build and release processes.
* Git facilitates parallel development streams.
* Tracking of changes as well as keeping source code safe.

Git workflow (Branching model):

Master <- Staging <- Development <- Feature branch
This branching model will make collaborations way more effective eliminating merge conflicts
when multiple developers get to work on the same project.

Initially, Staging and Development are created from Master, feature branches must be based on staging on creation.

When checking in changes, changes will be pushed to the feature branch and once the feature is ready a pull request will be created to pull the changes into development, once that's approved and all potential merge issues have been resolved another pull request into staging must be created and then the project lead will be responsible for merging changes from staging to Master for roll out into production.

Automated Builds and releases are created for the master branch only, for continuous integration and continuous delivery (CI/CD pipelines)

## 2.3 THE BASICS

There are a few basic things that should always be checked

Dyn Estate code style formatting
Good naming of variables –standardize across the domain and entities
Package structure naming
Exception handling
Strictest access to methods as possible
Class variables must be private
Code reuse – use existing exceptions, validators or commands.
Methods separated into logical bits for internal code reuse.
No System.out anywhere in production ready code.
No unused imports or variables
Comments and documentation are correct, refer to Documentation within code for further details.

## 2.4 PROJECT STRUCTURE

The project format prescribes to the format dictated by the technology :

For Java this requires a “src” folder for implementation java code.
Test code should be in a separate folder so that builds to the application environments can choose to exclude the test code. Test codes should typically not be included in any deployments to infrastructure environment.

## 2.5 Java Beans/Pojos

Beans should not contain any business logic in them, they should merely just contain the state of the application.

## 2.6 CONSTANTS

Enums should be used for constants and should be named so that the constants are easily found and intuitive. A Enum should be prefixed with an E. This makes the code more maintainable and intuitive.

## 2.7 LAMBDA

Lambda should not reduce the reusability of code or replace methods on concrete classes. The following examples are preferred usages of lambdas – the primary focus should be on readability. If an operation requires more than one statement, it should be implemented as a separate method rather than as a lambda expression.
When performing chaining, avoid chaining multilple method calls where a different result type is returned and not clearly identifiable.

// prefer
(newBenefit, oldBenefit) -> newBenefit.name.compareTo (newBenefit.name);

// avoid – parameter names should be clear and descriptive 
(p1, p2) -> p1.name.compareTo (p2.name);
 
// prefer
myValue -> myValue.callMyMethod(something);

// avoid – brackets are optional and not required if only one parameter is needed 
(myValue) -> myValue.callMyMethod(something);

// prefer
myValue -> myValue.callMyMethod(something);

// careful – if your lambda requires curly braces, more than one statement being executed it should be a defined method rather than a lambda expression.
myValue -> {  
    return myValue.callMyMethod(something);
}

// prefer – if including a functional interface as a method parameter, make it the last input parameter to the method except if var args is present, in which case it would be the second last parameter
public MyType getMyType (String myString, Function<String, MyType> myFunction) 

// avoid
public MyType getMyType (Function<String, MyType> myFunction, String myString) 
 

// prefer –  Optional<MyType> using Optional<MyType> 
Optional<MyType> myThing = getMyThing (value).orElse(something)
                 myThing = getMyThing (value).orElseThrow(new ValidationException(...))

// avoid: make use of the orElse, orElseGet and orElseThrow  methods available to Optional rather than.
Optional<MyType> myThing = getMyThing (value);
if (myThing.isPresent()) 
{
    //do stuff
}


## 2.8	PREDICATE FUNCTIONAL INTERFACE

// prefer 
public Optional<MyType> getMyTypeList (short myTypeCd)
{
    return myTypeList.stream().filter(myType -> mType.getTypeCd() == myTypeCd).findFirst();
}

// prefer – complex logic
public MyType getMyTypeList (short myTypeCd)
{
    // do some stuff stuff and find the type 
    return myType
}

//Only include the predicate function where there is a demonstrable need for it
public Optional<MyType> getMyTypeList (Predicate<MyType> myPredicate)
{
    return myTypeList.stream().filter(myPredicate).findFirst();
}

## 2.9 DOCUMENTATION WITHIN CODE

### 2.9.1 Classes

All classes should have the following documented
• Title
• Description of what the purpose of the class is. This allows other developers to work out
what the class does without reading through the code.
• Copyright
• Company
• Code Author

/**
* <p>Title: MyClassName</p>
* <p>Description: Provide a brief description of what the purpose of this class is 
* for. </p>
* <p>
* Copyright Notice
* ================
* This file contains proprietary information of Dyn Estate.
* Copying or reproduction without prior written approval is prohibited.
* Copyright (c) 2023
* </p>
* <p>Company: Dyn Estate</p>
* 
* @author MyFirstName MyLastName
* 
*/

### 2.9.2 Methods
All methods require JavaDocs:

Full description/explanation of the logic being performed: for getters and setter methods which have no logic a full description is not required if the naming of fields and methods are intuitive.
Input parameters
Expected output
Any exceptions and under what conditions they will be thrown
3 Logging

## 3.1 BASICS

The following should be adhered to for logging purposes:

[Java Logging frameworks to be used either log4j or slf4j ](https://sematext.com/blog/slf4j-tutorial)

User interface should have no or limited logging under exceptional conditions.
Internal UI application display error on screen and or log to Nagios
External UI application display user friendly message log to Nagios
Ensure logging does not cause any exceptions to be thrown.
Logging level configuration should be configured in the application server and all production environments set to ERROR or WARN level. DEBUG or INFO level is not allowed in a production environment.

### 3.1.1 What Logging is allowed

Audit trails are maintained within the database for forensic analysis, and may not be duplicated within log entries on the file-system. Under no circumstances may sensitive information be logged to file, this includes: user session details and access tokens, passwords, database connection strings, financial data (bank details, cred card details etc.), as well as any personal information.

### 3.1.2 How to Log

At times, log entries may contain user supplied input. This makes log entries prone to contain malicious content. To mitigate this all user supplied input must be escaped in case of malicious content whenever it forms part of a logging entry, whether stored to file or displayed to the end-user.

Such malicious content could:

compromise log monitoring systems or applications (e.g. a cross-site scripting attack on the built-in and default SysLog services of the Linux server)
manipulate log traces through log injection (e.g. editing or writing out additional logging entries that convolute or hide log traces)
compromise browsers through maliciously crafted error-output that is displayed to the end-user (e.g. reflective cross site scripting attack that scrapes a user session or cookie using malicious error output)
The likelihood and severity of facilitating malicious log entries is very high. More information on log injection is available here: https://www.owasp.org/index.php/Log_injection 

The current standard is to use log4j and implement debug logging which can be enabled through configuration if logging if required and justified. For maximum performance all loggings should be implemented in the following way:

if (LOGGER.isDebugEnabled())
{
LOGGER.debug("My Message" + someuniqueIdentifier, exception);
}

## 4 EXCEPTION HANDLING

The business logic layer is where the developer will be working the most. There are a few simple conventions that should be followed:

Naming of new Exception classes should always end with Exception depending on the type
When catching exceptions make sure open connections and clean-up is done in a finally block unless using ‘try-with-resources’.
Before creating new exceptions check if any already exist in Base Framework or other common projects. If these do not cover the exception case then create a new exception, extending where possible from the list of generic exceptions.
The exception messages should be concise and indicate the exact cause and supply all relevant information, for example an item number and/or branch number.

### 4.1 Creating New Exceptions

When creating a new exception then the question should be asked: “is there anything that can be done when this exception occurs?”
If there is nothing that can be done then the new exception should be an unchecked exception. This is necessary when throwing exceptions inside containers where if the exception thrown is checked then rollback does not automatically occur. For example two database updates and the second update fails and throws checked exception the first update would be committed.
However if the exception indicates a change in flow or that something can be done about the exception in the code then it should be a checked exception.

### 4.2 Handling of Checked Exceptions

Checked exceptions can be used to control the logical flow of the program: for instance if a checked exception indicates that a component is not available then the flow of control when the exception is thrown can be redirected so that the request is handled asynchronously. There should not be empty catch blocks; this would indicate that the exception should not have been checked.

### 4.3 Exceptions in Interface methods

Defining interface methods that throw exceptions should be carefully thought out. Interfaces that hide implementation functionality should not throw implementation specific exceptions. An example would be if an interface which throws a SQLException on a store method – the fact that the implementation of the persistence is a database means that if we implement file persistence the SQLException is not relevant but defined in the interface. These types of exceptions should be wrapped so that the interface contract holds for all implementations.

## 5 INDENTATIONS
The indentation is to be maintained at a tab.

### 5.1 WRAPPING LINES
When an expression will not fit on a single line, it must be broken according to these general principles:

Break after a comma.
Break before or after an operator, as long as consistency is preserved within a method of a class at the minimum.
Prefer higher-level breaks to lower-level breaks.
Align the new line with the beginning of the expression at the same level on the previous line.
Here are some examples of breaking method calls:

someMethod(longExpression1, longExpression2, longExpression3,
longExpression4, longExpression5);
var = someMethod1(longExpression1,
someMethod2(longExpression2,
longExpression3));
Line wrapping over condition statements should be defined as below for best readability:

//USE THIS INDENTATION INSTEAD
if((condition1 && condition2)
    || (condition3 && condition4)
    ||!(condition5 && condition6))
{
    doSomethingAboutIt(); //MAKE THIS LINE EASY TO MISS
}


Here are three acceptable ways to format ternary expressions:

alpha = (aLongBooleanExpression) ? beta : gamma;

alpha = (aLongBooleanExpression) ? beta
: gamma;
alpha = (aLongBooleanExpression)
  ? beta
  : gamma;
The ternary expression is allowed but must be in simple format, i.e. nesting of ternary expressions is not allowed.

### 5.2 NAMING GUIDELINES
### 5.2.1 General

Class names: These should be nouns, in mixed case with the first letter of each word capitalized. Try to keep your class names simple and descriptive. Use whole words—avoid acronyms and abbreviations (unless the abbreviation is much more widely used than the long form, such as URL or HTML). Abstract classes must start with the word Abstract.
Interface: Everyone must use the prefix "I" in your interface classes, such as IPart. Interface names should be capitalized like class names.
Methods should be verbs, in mixed case with the first letter lowercase, with the first letter of each internal word capitalized (Camel case).
Variables: are in mixed case with a lowercase first letter. Internal words start with capital letters. The choice of a variable name should indicate to the casual observer the intent of its use. One-character variable names should be avoided except for temporary “throwaway” variables. Common names for temporary variables are i, j, k, m, and n for integers; c, d, and e for characters.
Constants: The names of variables declared class constants and of ANSI constants should be all uppercase and words must be separated by underscores (“_”).

### 5.2.2 Package naming
All type declarations should follow standard java package naming. (all lowercase)

The prefix of a unique package name is always written in all-lowercase ASCII letters and should be one of the top-level domain names, currently com, edu, gov, mil, net, org, or one of the English two-letter codes identifying countries as specified in ISO Standard 3166, 1981. Subsequent components of the package name vary according to an organization’s own internal naming conventions. Such conventions might specify that certain directory name components be division, department, and project, machine, or login names. All projects need to pick a prefix. The project may split itself into any number of packages below this prefix. All package names are entirely lower case. Remember, java tools are case sensitive, and as of this writing somewhat inconsistent across platforms concerning package names. Two acceptable forms of packaging are:

o za.co.dynestate.<project> or com.dynestate.<project>
o Package is: countycode.companycode.departmentname.subpackagename.

### 5.2.2.1 Domain package example

In the root domain package generic interfaces, parent or abstract classes which are not product specific and are shared across the domain sub packages
Typically limited to only a few items or none, this root package should not increase in the number of classes over time by any substantial amount if it does sub packages should be identified and used.
“mypackage” could be product name, domain name or identity for the type of classes found in the package: Examples of these could be
![image](https://github.com/Kat-Dante/General-Development/assets/20598259/dc46b0e7-fd6e-4501-8fe3-daeab3c6428b)

### 5.2.2.2 Business package example

In the root package generic interfaces, parent or abstract classes which are not product/business process specific and are shared across the business sub packages
Typically limited to only a few items or none, this root package should not increase in the number of classes over time by any substantial amount if it does sub packages should be identified and used.

“mypackage” could be product, domain name, business process or identity for the type of classes found in the package: Examples of these could be
Examples
. business.policy.

## 6 DECLARATIONS
### 6.1 Number per line

Only one declaration per line is allowed since it encourages commenting. In other words:
int level; // indentation level
int size; // size of table

The following is not allowed:
int level, size;

### 6.2 Initialization
Try to initialise local variables where they’re declared. The only reason not to initialize a variable where it’s declared is if the initial value depends on some computation occurring first.

### 6.3 Placement
Put declarations only at the beginning of blocks. (A block is any code surrounded by curly braces “{” and “}”.) Don’t wait to declare variables until their first use; it can confuse the unwary programmer and hamper code portability within the scope.

The one exception to the rule is indexes of for loops, which in Java can be declared in the for statement:

for(int i = 0; i < maxLoops; i++) 
{ 
  ... 
}

### 6.4 Class and Interface Declarations
When coding Java classes and interfaces, the following formatting rules should be followed:

No space between a method name and the parenthesis open bracket starting its parameter list
A blank line between method declarations
Open brace “{” appears at the beginning of a new line following the declaration statement, indented to match the declaration statement.
Closing brace “}” starts a line by itself indented to match its corresponding opening statement, except when it is a null statement the “}” should appear immediately after the “{“, the exception to the rule is the “do-while” statement which must have the “while” statement on the same line as the closing brace “}”
class Sample extends Object 
{
   private int value1;
   private int value2;

   Sample(int i, int j) 
   {
      value1 = i;
      value2 = j;
   }

   int emptyMethod() 
   {}

   ...
}

## 6.5 STATEMENTS

### 6.5.1 Simple Statements
Each line should contain at most one statement. Example:

* argv++; // Correct
* argc++; // Correct
* argv++; argc--; // AVOID!

### 6.5.2 Compound Statement
Compound statements are statements that contain lists of statements enclosed in braces
“{ statements }”. See the following sections for examples.

The enclosed statements should be indented one more level than the compound statement.
Opening brace should be on a line of its own, indented to be in line with the start of the previous statement. The closing brace should also be on a line of its own indented to be inline with the opening brace.
Braces are used around all statements, even single statements, when they are part of a control structure, such as an if-else or for statement. This makes it easier to add statements without accidentally introducing bugs due to forgetting to add braces.
Standard Formatting and Naming
The normal Dyn Estate code standards apply to front-end development in the coding context (Java and JavaScript), but standards for HTML and CSS differ. These are noted in this document. In cases where no specific mention is made, normal code standards should be assumed to apply.
Any static files, such as .html pages, stylesheets, images, JavaScript files, etc., should be named in lower-case with hyphens instead of using camelCase. As an example, instead of

namingStandards.html

A correctly named file would be
naming-standards.html

### HTML
Contents
The HTML files should contain, as far as is possible, only HTML. There should be no inline styling (styles must be placed in the .css files) and no inline JavaScript (JavaScript should be in .js files)
The only exceptions with JavaScript are cases where it is necessary to pass a values into JavaScript (and the value could not be stored as an attribute on a tag). In these cases JavaScript can be included, but only to the point of calling another method that is located inside a JavaScript file.

HTML should be laid out to maximize readability for the developer, and not in an attempt to replicate what the HTML should look like on the page. The actual appearance of the HTML will depend on the types of elements that are used (block, inline, inline-block) and not on the layout of the mark up.
For example, when attempting to put a button next to a continuous line of text, this layout is not necessary.

This layout will produce the same page, but is easier to read and maintain.

### Tags
All tags used in HTML should be lower case. For example, <img must be used instead of <IMG.
All tags must be closed correctly – no open tags are allowed. Tags which allow self-closing, being HTML void elements, should be self-closed as per the HTML standards.

Semantically appropriate tags must be used when possible. For example,

tags should be used only when no other tags are suitable.
tags should be avoided altogether as styling and layout must be done through CSS, not through HTML.
Tags should be nested within other tags only as per the HTML spec. As an example,
tags (block-level elements) cannot be nested within
tags (inline elements). An attempt to nest them would result in the browser rendering an empty

tag, followed by a

.
### Minimal HTML
A minimal HTML file must contain the HTML5 document type, as well as the language attribute required by the specification on the <html> tag.

With regards to the <head> element, the title tag is a specification requirement for all files even if the title will not be visible. The character set must also be specified to avoid potential issues resulting from different encodings used across browsers.

All stylesheet links and JavaScript links should be placed within the <head> element.

Script and Link tags
Script and link tags should appear only in the <head> element, unless there are valid technical reasons to do otherwise.
Link tags must be of the form
The contextPath parameter is defined in the project’s web.xml with a value equal to the project’s deployed location.

Script tags must be of the form

Script tags must always include the closing </script> - they do not support the self-closing />.

### IDs
Do not add IDs to elements unless they are going to be used. IDs should be avoided for use in CSS except in extremely specific cases - classes should still be preferred even for specific cases to promote future re-usability. In JavaScript, classes should also be preferred over IDs.
As per other named elements in HTML/CSS, IDs should be named in lower-case with dashes, rather than with camelCase.

### UX and Accessibility
User experience (UX) is a key part of any online application – if the experience is poor, the users are unlikely to use it no matter what complex operations it can perform. Accessibility is also increasingly important – a well-structured and semantically correct usage of HTML can allow users with sensory-impairment to use the website through a range of helper technologies.

### Alt attributes on image tags

The alt attribute is used to indicate the alternate text of the image for people who either have images turned off or who are otherwise unable to view the images. Apart from being part of a good user experience and promoting accessibility, the alt attribute is a required attribute of img tags and so must be included with each image.

### CSS Naming
CSS naming standards differ from those found in the Java and C# environments. Whereas Java and C# use variants of camelCase for their naming conventions, CSS should follow a hyphen convention.

In addition, as per the semantic focus of HTML class names should be chosen to give information about its contents, rather than information about the appearance of the class. Names such as col1, col2, etc. must not be used as they provide no contextual information about what they are used for. Names such as blue-header should be avoided, in favour of names such as product-box, or primary-header.

Avoid long class names – instead of .product-information-box, .product-information-box-header, you should have a base class .product-information-box and then have rules based on that, such as
.product-information-box .header
In this case, it is fairly likely that once the name had been broken down that it would be more appropriate to style a semantically-correct tag rather than a class, such as an

<h1> tag.
.product-information-box h1
This has the benefit of making the mark up easier to read, as well as reducing the number of classes that have to be remembered when writing additional markup.

### Layout
There should be one master CSS file that defines the look and feel of the company’s websites.
For performance reasons, the majority of the site’s CSS should be contained within a single CSS file. In cases where a specific page has a large amount of CSS that is not shared by the rest of the pages, the CSS may be separated, but in general the pages should share the same look and feel and hence the same CSS file.

Within the CSS, rules should be grouped in the same way as they appear in the HTML – parent rules should appear first, followed by any child rules.
In addition, rules should also appear in order of descending specificity – that is, the most general rules first, such as a container, followed by more specific rules, such as a rule specifying divs within that container.

### Rules
Rules must be kept as brief as possible. Apart from readability issues, longer rules take more time to be parsed and affect the speed at which the page can be rendered. Rules which do not affect the appearance of the components should not be included.
When possible, rules should be focused on tags. When necessary, rules can be based around classes with more specific rules being the tags within those classes. Rules based on element IDs should be avoided.

### JavaScript Language Rules
All indentation must use two spaces, not a tab (Tabs may cause irratic behaviour).

### Naming
Naming standards for JavaScript are the same as for Java. Variables, methods and functions should be named using camelCase, as in setupPage, constants should be named in all-caps, such as AMOUNT_CAP.

### Variables
All variables must be declared using var – variables that are not declared with var are placed in a global scope and could cause conflicts with other variables.

### Semicolons
JavaScript attempts to perform implicit semicolon insertion when semicolons are not provided, with occasionally incorrect results. All expressions / assignments must end with a semicolon.

### Curly Braces Formatting
Unlike Java, the curly braces in JavaScript must be on the same line as the block that they relate to. This is because of the implicit semicolon insertion, which could potentially insert a semicolon and change the meaning of the code.

![image](https://github.com/Kat-Dante/General-Development/assets/20598259/ab4f2143-30ba-4ddc-9bd6-3168baa21a33)

Instead, use

![image](https://github.com/Kat-Dante/General-Development/assets/20598259/16d83ce2-ea1d-4616-85ce-f68cad3720ab)

### Array and Object construction
Literals should be used to construct arrays and objects. Instead of using

![image](https://github.com/Kat-Dante/General-Development/assets/20598259/f17fe0a9-52b7-4816-bc9b-a5f0b04675ae)

The following should be used instead as it avoids some potential issues with the arguments passed into the Array constructor.

![image](https://github.com/Kat-Dante/General-Development/assets/20598259/410c12ac-ad62-4e7a-b1b8-ae0b72539cf0)

Objects should be created inline as well – any object that is used will have various fields, and inline construction allows these to be set as it is created. As an example, instead of using

![image](https://github.com/Kat-Dante/General-Development/assets/20598259/5c8f5d09-7a88-48de-8f30-fafd154a0a1b)

You can inline the construction and declare the fields at the same time as using

![image](https://github.com/Kat-Dante/General-Development/assets/20598259/5421664a-5011-4051-a20d-61588c939a4f)

### Validations
Any validations on user input that are performed via JavaScript must be regarded simply as a convenience for the user and must not be relied upon to guarantee valid data. All data entered by the user must be revalidated on the server side.
Arithmetic operations should have the values explicitly converted to numbers.






































































































































































































































































































































































































































































