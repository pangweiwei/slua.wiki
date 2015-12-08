在自带的例子Circle里，通过MonoBehaviour每次update调用一个脚本函数update来实现在lua层面更新对象状态，profiler可以发现，这部分代码是没有gc alloc的.
 
在实际的工程开发过程中，LuaFunction.call的调用，需要斟酌是否需要优化，才能做到同样没有gc alloc，默认情况下，LuaFunction实现了4个重载版本，来帮助用户快速调用lua函数，这4个版本是：
 
public object call(object a1)
public object call(object a1,object a2)
public object call(object a1,object a2,object a3)
public object call(params object[] args)
 
其中前3个版本，如果传递进入lua的参数是object（非valuetype），则可以是无gc alloc的调用lua函数，最后一个版本提供给超过3个参数的函数调用，这个函数是有gc alloc的，如果你的工程中有常见的3个以上参数的调用，需要自行实现更多版本的方法调用，来保证不会产生gc alloc。
 
同样还需要注意，上面提到的参数是object，如果是valuetype也会产生box/unbox的gc alloc，所以如果有valuetype的参数，最好针对实现对应版本的call函数，为了不修改slua原始代码，你可以做一个extension方法，例如
 
static public LuaFunctionExtension {

    static public object call(this LuaFunction self,int a1) {
        int error=LuaObject.pushTry(state.L);

        LuaObject.pushValue(state.L,a1);
        if (innerCall(1, error))
        {
            return state.topObjects(error - 1);
        }
        

        return null;
    }
}
 
这样你就可以
func.call(100);
 
c#类型推导会自动进入int的重载版本，保证最优的去调用lua函数，而不产生额外gc alloc，其他参数类似。