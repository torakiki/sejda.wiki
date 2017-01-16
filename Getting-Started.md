# Getting started with sejda-console

`TODO`

# Getting started with Java API

Add the Sejda library dependency to your Maven project:

```
<properties>
	<sejda.version>2.13</sejda.version>
</properties>

<!-- sejda on bintray -->
<repositories>
	<repository>
		<id>bintray sejda</id>
		<url>http://dl.bintray.com/sejdapdf/maven</url>
	</repository>
</repositories>

<dependency>
	<groupId>org.sejda</groupId>
	<artifactId>sejda-core</artifactId>
	<version>${sejda.version}</version>
</dependency>
<dependency>
	<groupId>org.sejda</groupId>
	<artifactId>sejda-sambox</artifactId>
	<version>${sejda.version}</version>
</dependency>
```

We'll next write a simple class that splits a PDF document by text.

```
public final class SampleCode {

  public static void main(String[] args) {
    TopLeftRectangularBox textArea = new TopLeftRectangularBox(10, 20, 300, 400);
    SplitByTextContentParameters params = new SplitByTextContentParameters(textArea);
    params.addSource(PdfFileSource.newInstanceNoPassword(new File("/Users/edi/Desktop/input.pdf")));
    params.setOutput(new DirectoryTaskOutput(new File("/Users/edi/Desktop")));

    TaskExecutionService executionService = new DefaultTaskExecutionService();
    executionService.execute(params);
  }
}
```

A complete example project can be found in GitHub https://github.com/torakiki/sejda/tree/master/sejda-example

