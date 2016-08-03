# Using D3JS with RiotJS

## D3's merging enter & update inside a Riot's update 

Be careful with the enter/update style inside a riot update. On his great tutorial Mike Bostock from D3 proposes a shortcut to "Merging Enter & Update" (https://bost.ocks.org/mike/selection/#enter-update). This seems not working well if you are doing it in a Riot update. So if your code looks like the following:

    this.on("update", function () {
        var foos = d3.selectAll(".foo").data(dataFoos);
        var newFoos = foos.enter().append("div");
        foos.exit().remove();
        foos.attr("width", "100px");
    });

You should modify the last line to `foos.merge(newFoos).attr("width", "100px");` unless what your will not get the `newFoos` inside the update selection.