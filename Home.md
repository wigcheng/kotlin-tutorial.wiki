Welcome to the kotlin-tutorial wiki!

1. 注意var與val的差異 <br>
val is read only variable <br>
var can read/write. <br>

2. class vs object

object -> static class or variable such as singleton pattern

official definition:
If you need a singleton — a class that only has got one instance — you can declare the class in the usual way, but use the object keyword instead of class

當你剛好整個object就是static 的 function call，就可以使用 object的方式去定義這個物件，寫法上就可以簡便很多，如果你的物件是一個單純的class，但中間又有幾個需要是static就可能需要恢復使用class 搭配 companion object的寫法。

ex:

class Demo{ <br>
    companion object{ <br>
        fun showDemo() <br>
    } <br>
} <br>