## http

**【强制】**接口必须定义P级

* P0: 用户主体服务不可用，或涉及金钱的服务
* P1: 非主体服务，对用户体验有损
* P2: 非直接对用户服务，运营后台主体服务
* P3: 运营后台非主体服务

---

**【强制】** 接口必须做明确的参数校验
* 用户端的api必须覆盖（TODO:纳入sonar平台规则）
* 涉及金钱必须做强校验，多端校验。

*反例*：

* 用户提现传入负值参数，未对参数进行校验；利用该漏洞可进行充值

---
**【推荐】**url全部采用小写单词，除最后一个单词使用动词，其他使用名词，`api/模块名/[资源名][/...]/动词/[version]` 不允许使用占位符；
    

*正例*：GET: `/api/pms/privilege/get`  GET: `/api/ad/get/v1`

*反例*: GET: `/api/user/detail/{userId}`

---

**【强制】**对客户端/前端的**入参**全小写，单词之间用下划线分隔。

*说明*: 接口文档编写，入参名 : 类型， 是否可以空， 注释（包含格式，正确输入模式， 值域信息， 错误输入模式等）

*正例*:  type_ids : string, not null
          //类型,列表json,格式type_id,如：["1_123","2_345"] type见下面定义，id如果有就传资源id，没有传0，如"2_0"。无下划线，或者下划线前type不属于约定返回，或者下划线后id不为0或正确id都属于非法输入，返回值将没有对应项

---

**【强制】**响应参数使用json格式，并且结构如下

	{
	    "code": 200, //状态码，200表示成功
	    "message": "", //异常信息描述
	    "data": //结果数据结构，可以是[集合]或{对象}
	}

*正例*：推荐使用`@JsonController`注解封装

## rpc
#### 提供者
**【强制】**api版本必须遵守三段版本表示法：major.minor.build

* major: 重大版本变更，**发生不兼容性升级**
* minor：发布新特性，但服务**保证向后兼容**
* build：**bug fixed**版本

---

**【强制】**api包发布者应当遵循以下原则：

1. 精简可控原则。移除一切不必要的API和依赖，只包含 RPCService API、必要的领域模型对象、Utils类、常量、枚举等。如果依赖其它库，尽量是provided引入，让使用者去依赖具体版本号；无log具体实现，只依赖日志框架。
2. 稳定可追溯原则，每个版本的变化应该被记录。

---

**【强制】** 提供的RPC接口入参和出参必须为API模块里面定义的传输类型，不允许出现其它模块定义的类型，尤其是dao模块的数据

---

**【推荐】** 提供的RPC接口返回值使用Result包装使用如下标准结构，自己定义好RPC接口调用过程中有可能产生的异常枚举

	{
		 "success": true/false,
	    "code": PARAMS_VALIDATED, //错误码
	    "message": "用户ID不能为空", //异常信息描述
	    "data": //结果数据结构，可以是[集合]或{对象}
	}

---

**【推荐】** rpc interface需使用javadoc方式编写注释，并deploy *-javadoc.jar。

* class注释必须包含
	* 类描述，适用说明等
	* @author （可以多行写多个）
* method注释必须包含
	* 方法说明，注意事项
	* @param
	* @return
	* 异常码说明
* deprecated废弃的方法或类必须包含
	* 在方法或类上使用@Deprecated标注
	* @deprecated since version x.x.x
	* 说明替代方法，使用@link标注	
	
*正例*

	/**
	 * 类描述，适用说明等
	 * @author a (可以多行写多个)
	 * @author b
	 */
	public interface FoobarRpcService {
	
	    /**
	     * 方法说明，注意事项
	     * @param id 参数说明
	     * @return 返回值说明
	     * <p>异常码说明</p>
	     * <strong>PARAM_ERROR(异常码)</strong>：异常描述   推荐处理
	     */
	    RpcResult<FoobarDto> getFoobar(Integer id);
	    
	    /**
	     * @deprecated since 1.2
	     *  Replaced by {@link #getFoobar(int)}
	     */
	    @Deprecated
	    RpcResult<FoobarDto> foobar(Integer id, Long uid);
	
	}