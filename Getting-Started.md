# Getting started with sejda-console

```
# Download sejda-console
wget https://github.com/torakiki/sejda/releases/download/v3.0.0.M25/sejda-console-3.0.0.M25-bin.zip

# Unzip
unzip sejda-console-3.0.0.M25-bin.zip

# Merge 2 PDF documents
./sejda-console-3.0.0.M25/bin/sejda-console merge --files /Users/edi/Desktop/test.pdf /Users/edi/Desktop/test1.pdf --output /Users/edi/Desktop/merged.pdf
```

**Next**: Have a look at [all the available tasks](https://github.com/torakiki/sejda/wiki/Tasks).

# Getting started with sejda-sdk-api

Add the Sejda SDK Java library dependency to your Maven project:

```
<properties>
	<sejda.version>3.0.0.M25</sejda.version>
</properties>

<!-- sejda is hosted on bintray -->
<repositories>
	<repository>
		<id>bintray sejda</id>
		<url>http://dl.bintray.com/sejdapdf/maven</url>
	</repository>
</repositories>

<dependency>
  <groupId>org.sejda</groupId>
  <artifactId>sejda-sambox</artifactId>
  <version>${sejda.version}</version>
</dependency>
<dependency>
  <groupId>org.sejda</groupId>
  <artifactId>sejda-icepdf</artifactId>
  <version>${sejda.version}</version>
</dependency>
```

We'll next write a simple class that splits a PDF document by pages: `1-10`, `11-20` and `21-end`.

```
public final class SampleCode {

  public static void main(String[] args) {
    // configure the split by pages task
    SplitByPagesParameters taskParameters = new SplitByPagesParameters();

    // which file should be split
    taskParameters.setSource(PdfFileSource.newInstanceNoPassword(new File("/Users/edi/Desktop/test.pdf")));

    // split at pages 10 and 20
    taskParameters.addPage(10);
    taskParameters.addPage(20);

    // where to output PDF document results
    taskParameters.setOutput(new DirectoryTaskOutput(new File("/Users/edi/Desktop")));


    TaskExecutionService executionService = new DefaultTaskExecutionService();
    executionService.execute(params);
  }
}
```

A complete sample project can be found in GitHub https://github.com/ediweissmann/sejda-java-api-example

