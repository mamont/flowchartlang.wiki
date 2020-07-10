# Wtf is Flowchartlang?

Don’t know about you, but we’re tired of drawing flowchart diagrams (as well as other diagrams) using mouse. It’s hard to draw, cumbersome to embed, and annoying to support

Internet knows a bunch of wonderful tools to create sequence chart diagrams using text. Why can’t we do the same for the flowchart diagrams, block diagrams, etc?

We believe, we can!

# What do we want to do exactly?

Our goal is to provide a simple language to describe charts, and the tooling to interpret it and produce visualisations.

### Requirements
* To solve customer’s (our) problem, the solution should be embeddable in every web application - web page, wiki page, markdown files, etc. To achieve that the stack should employ frontend web tech - JS, Webassembly, whatnot
* We need clear separation between AST (parsed chart model) and visualiser, to make sure we can develop and improve them separately, provide different visualisers, chart types, etc.
### To achieve that we need the following:
1. Language itself
2. Parser
3. Visualiser


# Language

## Requirements

* Language should be declarative (e.g HTML, CSS, SVG)
* Language should be simple - we’re ready to sacrifice some features in order to provide simple and smooth customer experience
* It should be as close to the natural language as possible, not the overcomplicated monstrosity 

Great example is here: https://www.websequencediagrams.com/examples.html 

## User stories
TBD

## Language implementation
Flow charts, block diagrams, etc, essentially are the directed graphs.
Thus we need a language to describe graphs
### What kind of objects do we need?

* Block * - the vertex of the graph. 
> Types of block:
>> * entity * (default) - just a block. N inputs, N outputs
>> * condition * - N inputs, N outputs, each output has to have a condition


* Link * - the edge of the graph.
> Types of edge:
>> * directed * (default) - indicating the direction of the link
>> * non-directed * - line without direction

