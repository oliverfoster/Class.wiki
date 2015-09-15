| Function | Description |
| -------- | ----------- |
| extend({})   | To extend a new class from an existing one |
| ascend(function name () {})   | To extend a class function calling the previous class functions from first prototype to last |
| descend(function name () {})  | To extend a class function calling the previous class functions from last prototype to first |
| parents(instance)  | Returns all instance prototypes / Classes in extend order |
| parent(instance)  | Returns immediate instance prototype / Class |
| getInstance(instanceUID) | Returns instance by uid |
| removeInstance(instanceUID) | Removes instance from instance register |
| getClass(className) | Returns class by name |
| getClassesOf(className, absoluteOnly) | Returns all Classes with(absoluteOnly=false)/of(absoluteOnly=true) this className |
| getInstancesOf(className, absoluteOnly) | Returns all instances with(absoluteOnly=false)/of(absoluteOnly=true) this className |
| registerClass(className, cls) | Used to manually register a class constructed by hand |
| unload() | Destroy all instances and Classes |

Uses:

{code:javascript}

Class.extend("NewClass1", {

    initialize: function(a,b,c) {
        console.log("NewClass1: class " + this.className + " instantiated. " + " extends from " + this.classChain);
        console.log(a,b,c);
    }
});

Class.extend("NewClass2", {

    initialize: Class.ascend(function initialize(a,b,c) {
        alert("NewClass2: class " + this.className + " instantiated. " + " extends from " + this.classChain);
    })

});

var instance1 = new NewClass1(1,2,3);
var instance2 = new NewClass2(1,2,3);

{code}