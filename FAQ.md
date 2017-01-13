# Sejda FAQ

## What is Sejda? 

Sejda is an open source task oriented PDF editor and SDK library. It can merge, split, compress, crop, rotate, watermark PDF documents. See [complete list of tasks](https://github.com/torakiki/sejda/wiki/Tasks).

## How do I use Sejda?

`sejda-console` is a command line tool that can be used directly from the terminal or from your own code.

`sejda-console` works on Windows, Linux and Mac. It is written in Java and requires a `JRE` to be installed on the machine.

A basic usage example: 

`$> bin/sejda-console merge -f a.pdf -f b.pdf -o merged.pdf`

## Is Sejda free?

Sejda AGPL license is for developers who share the entire application source code with the open-source community as free software under an AGPL compatible license.

As soon as you want to use Sejda in a closed source, proprietary environment, you have to purchase a commercial license. [Pricing and plans](http://www.sejda.org/pricing)

## Does Sejda implement the PDF specification?

Sejda uses [SAMbox](https://github.com/torakiki/sambox) for low level PDF document processing. [SAMbox](https://github.com/torakiki/sambox) is a [PDFBox](https://pdfbox.apache.org/) fork that we modified and maintain, as PDF engine for most of the tasks. [ICEpdf](http://www.icesoft.org/java/projects/ICEpdf/overview.jsf) can be alternatively used for PDF to image conversion tasks. 

## What is a task in Sejda domain?

A Sejda task is one of the available PDF documents manipulations: merge, split by bookmarks, split by pages, crop, etc are tasks. 
