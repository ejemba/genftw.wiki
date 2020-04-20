Let's write some generators!

The goal of this page is to help you get up and running with GenFTW. This is a step-by-step walkthrough that covers most features (except really advanced ones) and explains them in detail.

Our guide will focus on using GenFTW in Eclipse. However, it should be easy to adapt examples covered in this guide to other development or build environments.
Sample project


Imagine our project uses some dependency injection framework to achieve loose coupling and better testability of its components. To simulate this scenario, let's create an annotation that indicates that the annotated type (class or interface) participates in dependency injection:
```
@Target(ElementType.TYPE) 
@Retention(RetentionPolicy.RUNTIME) 
public @interface InjectableComponent {}
```
Now imagine we have some project types using the @InjectableComponent annotation:

```
@InjectableComponent 
public class AcmeFooClass {}

@InjectableComponent 
public interface AcmeBarInterface {}
```

Let's say we want to generate an interface that acts as provider for all injectable components:

``` 
// This interface should be generated 
public interface InjectableComponentProvider {

   AcmeFooClass getAcmeFooClassInstance();

   AcmeBarInterface getAcmeBarInterfaceInstance();

} 

```

Your first generator

When writing generators, we basically need to: 
1. Identify which project elements are relevant when producing output file(s) 1. Decide if we want to produce one file per all matched elements (for-all strategy), or one file per each matched element (for-each strategy) 
1. Write the template that produces relevant output file(s)

For our ```InjectableComponentProvider``` example, it means that: 
1. We need to match classes and interfaces that carry the ```@InjectableComponent``` annotation 
1. We are producing one file per all matched elements (  ```InjectableComponentProvider.java```  ) 
1. Our template needs to iterate through all matched elements, writing corresponding getter methods

Let's put the words above into code:

``` 
@Generator 
public interface AcmeGenerator {

    @Produces(
          output = "com/acme/InjectableComponentProvider.java", 
          template = "com/acme/InjectableComponentProvider.java.ftl") 
    @ForAllElements ( 
         @Where( 
              kind = { ElementKind.CLASS, ElementKind.INTERFACE }, 
              annotations = "com.acme.InjectableComponent", 
              matchResultVariable = "injectableComponents")) 
     void generateInjectableComponentProviderInterface();
} 
```

```AcmeGenerator``` describes a generator to be interpreted by GenFTW annotation processor. Since annotation processors are typically invoked before compiling project source files, there's usually no way for an annotation processor to load and use project classes directly (they are not compiled yet). This is why we represent GenFTW generators using Java interfaces and annotations. Annotation processors have access to static, language-level constructs of all project elements (classes, interfaces, methods, etc.), but they cannot use them at runtime.

Generator method explained

Let's examine the ```generateInjectableComponentProviderInterface``` method in more detail.

The ```@Produces``` annotation designates a generator method that produces some output file(s). You can name your @Produces method whatever you like, it has no impact on the actual processing. The same holds true for @Produces method signature: since generators are represented by interfaces without implementations, signature of a generator method is irrelevant to its processing. We might change the return type from void to boolean and all we would get is a warning from GenFTW that the signature contains unnecessary elements, such as non-void return type.

Here's a brief description of individual @Produces annotation options:

| Option | What it does | |:-----------|:-----------------| | output | Output file pathname, relative to output root location (see below). | | outputRootLocation | Location where output file(s) will be placed. This can be either SOURCE_OUTPUT (generated source directory, e.g. generated directory in our project), or CLASS_OUTPUT (generated class file directory). Default value is SOURCE_OUTPUT. | | template | Template file pathname, relative to template root location (configured by genftw.templateRootDir processor option). |
Matching source elements

Let's move on to the @ForAllElements annotation. Remember the for-all and for-each strategies explained earlier? GenFTW provides you with a declarative element matching API that can be used to match desired project elements and provide them to the template. This is one of GenFTW key features when it comes to writing generators, since project element meta-information is almost always the single source of dynamic input for annotation processors in general. It wouldn't make sense to have a template without some dynamic input, right?

GenFTW lets you decide how your @Produces methods should be processed with regard to matched elements. You can: 
* Produce one output file per all matched elements using @ForAllElements annotation (for-all strategy) 
* Produce one output file per each matched element using @ForEachElement annotation (for-each strategy)

The value of both annotations defines source element match criteria (@Where) to use with for-all and for-each strategies.

In our example, we use following element match criteria:
```
@Where ( 
   kind = { ElementKind.CLASS, ElementKind.INTERFACE }, 
   annotations = "com.acme.InjectableComponent", matchResultVariable = "injectableComponents")
```

This tells GenFTW to match class and interface elements that carry ```com.acme.InjectableComponent``` annotation, and provide them to the template as injectableComponents variable. See element matching page to learn more about matching elements using @Where annotation.

Running your generators

Being a JSR-269 framework, GenFTW allows you to plug your generators into any Java tool that supports JSR-269 annotation processing API. This includes the standard Java compiler (Eclipse Java compiler in our case).

Since we already configured our project for annotation processing, all we have to do to run our ```AcmeGenerator``` is a full Eclipse project build (Project | Clean). In general, each time we want to regenerate project artifacts, we simply rebuild the project.
Writing the template

So, we have our AcmeGenerator in place and configured with GenFTW annotations. After full project build, Eclipse shows an error in AcmeGenerator source file. But why? Let's take a look at the error:

This doesn't look like a standard Java compiler error. It's actually an error reported by GenFTW annotation processor. It tells us that we forgot to write the ```InjectableComponentProvider.java.ftl``` template.

Now you might be wondering how GenFTW convinced Eclipse to display this error in Eclipse-specific way (red squiggly line under generator method). The truth is, GenFTW did nothing special besides logging the error using JSR-269 Messager API (the standard API available to annotation processors to report errors, warnings and other notices). If you look at the annotation processing configuration screenshot above, you'll see a check box titled "Enable processing in editor". This makes Eclipse Java editor aware of messages contributed by annotation processors.

All that's missing is the InjectableComponentProvider.java.ftl template file placed in com.acme package:

``` 
package com.acme;

// This interface is now generated public interface InjectableComponentProvider {

<#list injectableComponents as c> ${c.qualifiedName} get${c.simpleName?cap_first}Instance();

} 

```

After full project build, InjectableComponentProvider interface will appear under generated source folder:

``` 
package com.acme;

// This interface is now generated 
public interface InjectableComponentProvider {

   com.acme.AcmeFooClass getAcmeFooClassInstance(); 
   com.acme.AcmeBarInterface getAcmeBarInterfaceInstance();

} 
```
Working with matched elements

Let's examine the InjectableComponentProvider.java.ftl template file in more detail. Here is the dynamic part of the template that produces getter method signatures:
```
  <#list injectableComponents as c> 
         ${c.qualifiedName} get${c.simpleName?cap_first}Instance(); 
  </#list>
```

We are looping through the injectableComponents variable using FreeMarker list directive, with c being the loop variable for the current iteration. In this case, injectableComponents contains all elements matched by our generator method that are passed to the template using @Where annotation's matchResultVariable value.

Within the loop, there are some FreeMarker expressions:

| Expression | What it does | |:---------------|:-----------------| | ${c.qualifiedName} | Invoke getQualifiedName method on the loop variable | | ${c.simpleName?cap_first} | Invoke getSimpleName method on the loop variable, and capitalize first word of the method result |

What we are actually doing here is calling Java methods on individual elements of the injectableComponents variable. All elements matched by GenFTW are specializations of the Java Mirror API Element interface. Since we're matching class and interface elements, injectableComponents will contain TypeElement instances representing classes and interfaces. We can therefore safely call specialized methods like TypeElement's getQualifiedName in our template.
Generating multiple files

Following our AcmeGenerator example, imagine our project uses the data transfer object pattern to exchange data with other systems. A data transfer object (or DTO in short) might look like this:

``` 
public class PersonDto {

   private String name; 
   private int age;

public String getName() { return name; } public void setName(String name) { this.name = name; }

public int getAge() { return age; } public void setAge(int age) { this.age = age; }

} 
```

Maintaining DTO classes by hand can be a daunting task. Let's simplify this by having all DTO classes generated from their DTO descriptors:
```
@Target(ElementType.TYPE) 
@Retention(RetentionPolicy.RUNTIME) 
public @interface DtoSource {}
 
@DtoSource 
public class Person {

    String name; int age;

} 
```

What we want is a DTO implementation generated for each class that carries the @DtoSource annotation. In our example, PersonDto should be generated from Person each time we build the project.
Adding new generator method

Let's extend our AcmeGenerator by adding new generator method:

``` 
@Generator 
public interface AcmeGenerator {

   @Produces( 
       output = "{packageElementPath}/{elementSimpleName}Dto.java", 
       template = "com/acme/DtoImplementation.java.ftl") 
   @ForEachElement ( 
       @Where( 
          kind = ElementKind.CLASS, 
          annotations = "com.acme.DtoSource", 
          matchResultVariable = "dtoSource")) 
    void generateDtoImplementation();
} 
```

Here is the DtoImplementation.java.ftl template file referenced by our new generator method:

``` 
package ${elementGoodies.getPackageOf(dtoSource)};

// Generated from ${dtoSource.qualifiedName} public class ${dtoSource.simpleName}Dto { 
     <#assign allMembers = elementUtils.getAllMembers(dtoSource)> 
     <#assign fields = ElementFilter.fieldsIn(allMembers)>

// Fields <#list fields as f> private ${f.asType()} ${f.simpleName};

// Getters and setters 
<#list fields as f> 
    public ${f.asType()} get${f.simpleName?cap_first}() { return ${f.simpleName}; } 
    public void set${f.simpleName?cap_first}(${f.asType()} ${f.simpleName}) { this.${f.simpleName} = ${f.simpleName}; }

} 
```

After full project build, PersonDto class will appear under generated source folder:

``` 
package com.acme;

// Generated from com.acme.Person public class PersonDto {

// Fields private int age; private java.lang.String name;

// Getters and setters 
public int getAge() { return age; } 
public void setAge(int age) { this.age = age; } 
public java.lang.String getName() { return name; } 
public void setName(java.lang.String name) { this.name = name; }

} 
```
For-each output variables

The generateDtoImplementation method uses @ForEachElement annotation to indicate that new output file should be produced per each matched element. Our @Where criteria tells GenFTW to match class elements that carry com.acme.DtoSource annotation, and provide them to the template as dtoSource variable.

But what about those variables placed in @Produces annotation's output value? As you may have guessed, @ForEachElement allows you to use some special variables within the output value. Here's a brief description of these special variables:

| Variable | What it stands for | |:-------------|:-----------------------| | elementSimpleName | Simple name of the (currently) matched element, e.g. Person for type element representing class com.acme.Person. | | packageElementPath | Relative pathname of the package element that encloses the (currently) matched element, e.g. com/acme for type element representing class com.acme.Person. |

Since we're producing one output file per each matched element, we use these variables to parametrize the output file pathname.
Advanced template techniques

The DtoImplementation.java.ftl template file may look complex, but it's actually quite simple in what it does.

In order to print the Java package declaration within the generated file, we use elementGoodies template variable representing an instance of GenFTW ElementGoodies class. This template variable, along with some others, is provided by GenFTW to all templates. The FreeMarker expression elementGoodies.getPackageOf(dtoSource) simply invokes the getPackageOf method on elementGoodies instance using dtoSource (currently matched element) as the method parameter.

Here's a list of common template variables provided by GenFTW to all templates:

| Variable | What it represents | |:-------------|:-----------------------| | elementUtils | JSR-269 Elements instance reference, containing standard element utilities. | | elementGoodies | GenFTW ElementGoodies instance reference, that complements standard Elements utilities. | | ElementFilter | JSR-269 ElementFilter static (class) reference, containing methods used to filter elements of interest. | | enums | FreeMarker hash variable used to access all standard Java enum classes, e.g. enums["java.math.RoundingMode"]. |

TODO
Meta-data matching

TODO