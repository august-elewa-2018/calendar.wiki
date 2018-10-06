final projects  
 

Complements - Ludo
* [DOM](https://www.digitalocean.com/community/tutorial_series/understanding-the-dom-document-object-model)
* [Browser](https://medium.com/@monica1109/how-does-web-browsers-work-c95ad628a509)  
  
Prachi Projects:  
* RESTful API in steps:  
    * build one all in a single file  
    * refactor it into MCL + H/V written in express  
        * 
    * refactor it into a service using a router  
        * [example to practice on](https://github.com/elewa-academy/refactor-to-api) - app/component -> service
        * [example to study](https://github.com/elewa-academy/services-logic-data)  
        * [router.js example](https://github.com/elewa-academy/express-router)  
  
for devendra:  
* [map, reduce, ...](https://gist.github.com/Atlas7/7d702913b4697d3f1369e987745a375d) 
* classes and the like  
    * [prototypical inheritance](https://github.com/elewa-academy/prototypical-inheritance)     
    * OOP: [no inheritance](https://github.com/elewa-academy/programming-paradigms/blob/master/oop-object-literals.md), [factories](https://github.com/elewa-academy/programming-paradigms/blob/master/oop-factories.md), [classical](https://github.com/elewa-academy/programming-paradigms/blob/master/oop-classical.md)  
    * [inheritance design patterns](https://github.com/elewa-academy/inheritance-design-patterns)  
    * [very nice stackoverflow on prototypes](https://stackoverflow.com/questions/2800964/benefits-of-prototypal-inheritance-over-classical)   
    * [awesome constructor diagram](https://stackoverflow.com/questions/29155986/javascript-diagram-to-explain-inheritance-proto-and-prototype)  
```js
function constr(_a) {
  this.a = _a;
};
constr.prototype.b = function() {
  return this.a;
};

let instance = constr('a');

let read_c;
{ // = instance.b();
  let inheritance = {
    b: constr.prototype.b
  };
  let context = {
    a: instance.a;
  }
  let ret_val;
  constr_proto_b_frame: {
    ret_val = context.a;
    break constr_proto_b_frame;
  };
  read_c = ret_val;
};
```
    
react virtual dom:  
* [kung fu](http://reactkungfu.com/2015/10/the-difference-between-virtual-dom-and-dom/)  
* [codedamn](https://www.youtube.com/watch?v=RquK3TImY9U)  
* [fullstack](https://www.youtube.com/watch?v=d7pyEDqBDeE)  
* [general assembly](https://www.youtube.com/watch?v=cSVKvWnAj0c)  
* [gethyl](https://medium.com/@gethylgeorge/how-virtual-dom-and-diffing-works-in-react-6fc805f9f84e)  
* [codeacademy](https://www.codecademy.com/articles/react-virtual-dom)  

  