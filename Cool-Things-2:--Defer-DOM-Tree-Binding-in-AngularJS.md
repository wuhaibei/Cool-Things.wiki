#Problem
The page is frozen when containing a large number of rows in a table. for example, I have something like this:

    <table class="items" style="width: 100%" >
    <thead>
        <th width="33%">Id</th>
        <th width="33%">Name</th>
        <th width="34%" align="left">Message</th>
    </thead>
    <tbody>
        <tr ng-repeat="item in items" class="item">
            <td width="33%" align="center"><span>{{$index + 1}}</span></td>
            <td width="33%" align="center"><span class="name">{{ item.name }}</span></td>
            <td width="34%">
                <a ng-click="showChart(item)" class="showChart">
                    <span style="color: darkorange">{{item.message}}</span>
                </a>
                <div class="eidoWelcomeMessage" ng-show="item.showChart">
					<span style="color: darkblue; font-size: 12pt;">						
                        <super-chart data="item.chartData"></super-chart>
					</span>					
				</div>
            </td>
        </tr>
    </tbody>
    </table>

**_1. items contain more than 1000 items_**

**_2. item.chartData will bind to super-chart directive as well_**

#To solve this problem

Delaying the binding of DOM trees, thank Ben Nadel for sharing a simple solution on that (http://www.bennadel.com/blog/2557-defer-dom-tree-binding-in-angularjs-with-delayed-transclusion.htm). I just converted it to fit in my requirements.

To clarify his solution, I would like to summarize in my way. 

step 1: Extract the Delay DOM element at compile(element, attributes), and store the extracted element in the $compile function.
    
    function compile(element, attributes){
        var toBeExtractedDiv = element.find("div.classname").remove();
        var toBeTranscludedDiv = $compile(toBeExtractedDiv);
        return link($scope, element, attributes)
    }


step 2: Transclude the extracted element, Inject the DOM element and Apply $scope on the injected element

    function link($scope, element, attributes){
        element.on("mousedown", "tr a.showChart", function(event){
               var parent = $(this).parent();
               var localScope = parent.scope();
               // ******************************
               // we are compiling the clone of the extracted element because the original element has been removed from DOM in the above compile function. 
               // To access your clone, you have provide clone function to get the element reference. 
               // ******************************
               function cloneAttachFn(extractedEleClone, $scope){
                   parent.append(extractedEleClone);
               }
               toBeTranscludedDiv(localScope, cloneAttachFn);              
               localScope.$apply();
        })
    }

Full Example Code: https://github.com/wuhaibei/Cool-Things/blob/master/deferUIDisplay.html