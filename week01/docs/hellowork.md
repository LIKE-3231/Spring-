Hello 接口规格文档（Spring Boot 3.5.11）
1. 核心目标
  开发一个 Hello 接口，返回统一格式的欢迎信息，用于验证 Spring Boot 4.0.3 项目的基本配置是否正确。

2. 业务规则
  接口路径：GET /api/hello
  请求方式：GET
  请求参数：无请求体，无查询参数
  返回格式：JSON，使用统一包装类 ResultVO<String>
  返回字段说明：
  code：固定为 200，表示成功
  msg：固定为 "success"，表示成功信息
  data：欢迎语字符串，例如 "Hello Spring Boot 3.5.11“

3. 环境要求
  Spring Boot 版本：3.5.11
  Java 版本：21.0.8.8
  服务端口：默认 8080

4. 输入输出
  4.1 输入
  无请求体
  无查询参数
  4.2 输出
  成功示例：
  json
  {
    "code": 200,
    "msg": "success",
    "data": "Hello Spring Boot 4.0.3"
  }

5. 验收标准
  项目能成功启动
  访问 /api/hello 返回 HTTP 状态码 200
  返回 JSON 结构中包含 code、msg、data 三个字段
  data 字段内容为非空字符串，表达欢迎信息

6. 参考代码示例

   HelloController.java

```
package top.zd.hellesample;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class HelloController {

    @GetMapping("/hello")
    public ResultVO<String> hello() {
        return ResultVO.success("Hello Spring Boot");
    }
}
```

....

```
HelloSampleApplication.java
```

```
package top.zd.hellesample;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class HelloSampleApplication {
    public static void main(String[] args) {
        SpringApplication.run(HelloSampleApplication.class, args);
    }
}
```

......

```
ResultVO.java
```

```
package top.zd.hellesample;

/**
 * 统一返回结果包装类
 * @param <T> 数据类型
 */
public class ResultVO<T> {
    private Integer code;
    private String msg;
    private T data;

    // 无参构造（JSON序列化必须）
    public ResultVO() {}

    // 全参构造
    public ResultVO(Integer code, String msg, T data) {
        this.code = code;
        this.msg = msg;
        this.data = data;
    }

    // 快速构建成功响应的静态方法
    public static <T> ResultVO<T> success(T data) {
        return new ResultVO<>(200, "success", data);
    }

    // Getter & Setter
    public Integer getCode() {
        return code;
    }

    public void setCode(Integer code) {
        this.code = code;
    }

    public String getMsg() {
        return msg;
    }

    public void setMsg(String msg) {
        this.msg = msg;
    }

    public T getData() {
        return data;
    }

    public void setData(T data) {
        this.data = data;
    }
}
```
