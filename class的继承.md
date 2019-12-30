1.Object.getPrototypeOf()：此方法可用来判断，一个类是否继承了另一个类

2.super

有两种用途：
①.作为函数调用时，只能用在子类的constructor中，表示调用父类的constructor
②.作为对象使用时，在普通方法中，指向父类的原型对象；在静态方法中，指向父类

ES6规定，在子类普通方法中通过super调用父类的方法时，方法内部的this指向当前的子类实例。在子类的静态方法中通过super调用父类的方法时，父类方法内部的this指向当前的子类，而不是子类的实例。

3.prototype属性和_proto_属性

在ES5的实现中，每一个对象都有_proto_属性，指向对应的构造函数的prototype属性。