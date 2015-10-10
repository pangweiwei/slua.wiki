slua 版本: 0.8.6

自行添加函数 到 LuaObject_overload.cs

static public bool checkType(IntPtr l, int p, out UnityEngine.Transform[] pars)
{
    LuaDLL.luaL_checktype(l, p, LuaTypes.LUA_TTABLE);
    int n = LuaDLL.lua_rawlen(l, p);
    pars = new UnityEngine.Transform[n];
    for (int k = 0; k < n; k++)
    {
        LuaDLL.lua_rawgeti(l, p, k + 1);
        checkType(l, -1, out pars[k]);
        LuaDLL.lua_pop(l, 1);
    }
    return true;
}