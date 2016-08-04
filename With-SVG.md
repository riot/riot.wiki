# Using RiotJS with SVG

Scalable Vector Graphics: https://en.wikipedia.org/wiki/Scalable_Vector_Graphics

## SVG attributes inside a Riot custom-tag

If you use Riot expressions for SVG attributes inside a Riot custom-tag, like in the following code:

    <mytag>
        <svg width={myWidth} ></svg>
        <script>
          this.witdth = 42;
        </script>
    </mytag>
You can encounter the following SVG error `Unexpected value {myWidth} parsing width attribute.` This seems to happen because RiotJs is delaying evaluation of the expression in the goal of getting some information from a pre-build HTML (SVG in this case). This is working well with HTML but at the time of writing there is a problem with SVG. the SVG receive the unevaluated expression and generates an error about it.

To fix this you should prefix your SVG attributes with `riot-`, like this: `<svg riot-width={myWidth} ></svg>` and everything is fine.