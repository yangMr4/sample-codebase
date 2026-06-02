
# 解决 Long 类型精度丢失问题

## 一、问题背景

### 1. 问题原因

| 场景 | 说明 |
|------|------|
| JavaScript 数字精度限制 | JavaScript 的 `Number` 类型最大安全整数为 `2^53 - 1`（即 9007199254740991） |
| 雪花算法 ID | 项目使用雪花算法生成 64 位 Long 类型 ID，超出 JavaScript 安全整数范围 |
| JSON 序列化传输 | 后端将 Long 序列化为 JSON 数字传到前端时，超出部分会被截断 |

### 2. 精度丢失示例

```
原始 ID（Long）: 1263130668283695104
前端接收后（Number）: 1263130668283695000  ← 末尾被截断，数据错误！
```

---

## 二、项目解决方案

### 1. 核心方案

项目采用 **Jackson 序列化注解** 的方式，将 Long 类型转换为字符串传输。

### 2. 关键代码

在响应 DTO 的 Long 类型字段上添加 `@JsonSerialize` 注解：

```java
import com.fasterxml.jackson.databind.annotation.JsonSerialize;
import com.fasterxml.jackson.databind.ser.std.ToStringSerializer;

public class PassengerQueryResp {
    @JsonSerialize(using = ToStringSerializer.class)
    private Long id;

    @JsonSerialize(using = ToStringSerializer.class)
    private Long memberId;
    // ...
}
```

**文件位置**：`train/member/src/main/java/com/jiawa/train/member/resp/PassengerQueryResp.java`

### 3. 序列化效果对比

```json
// 未使用注解（会丢失精度）
{
  "id": 1263130668283695104,
  "memberId": 1263130668283695105
}

// 使用注解后（字符串形式，无精度丢失）
{
  "id": "1263130668283695104",
  "memberId": "1263130668283695105"
}
```

---

## 三、注解说明

### 1. 注解作用

| 注解 | 作用 |
|------|------|
| `@JsonSerialize` | 指定字段的序列化器 |
| `ToStringSerializer.class` | Jackson 内置序列化器，将数值类型转换为字符串 |

### 2. 工作原理

```
┌─────────────────────────────────────────────────────────────────┐
│                    数据传输流程                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  后端: Long id = 1263130668283695104L                          │
│         │                                                       │
│         ▼                                                       │
│  @JsonSerialize(using=ToStringSerializer.class)                 │
│         │                                                       │
│         ▼                                                       │
│  JSON 输出: "id": "1263130668283695104"  ← 字符串形式          │
│         │                                                       │
│         ▼                                                       │
│  前端接收: String id = "1263130668283695104"                   │
│         │                                                       │
│         ▼                                                       │
│  使用时: Number(id) 或直接作为字符串使用                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 四、项目应用场景

### 1. 应用位置

项目中所有需要传输到前端的 **Long 类型主键字段** 都使用了此注解：

| 响应类 | 字段 | 文件路径 |
|--------|------|----------|
| PassengerQueryResp | id, memberId | [PassengerQueryResp.java](file:///e:\源码+word文档（独家提供）\课程源码\train-master\train\member\src\main\java\com\jiawa\train\member\resp\PassengerQueryResp.java) |
| DailyTrainQueryResp | id | [DailyTrainQueryResp.java](file:///e:\源码+word文档（独家提供）\课程源码\train-master\train\business\src\main\java\com\jiawa\train\business\resp\DailyTrainQueryResp.java) |

### 2. 使用原则

- **必须使用**：雪花算法生成的 ID（如 `SnowUtil.getSnowflakeNextId()`）
- **建议使用**：所有可能超过 JavaScript 安全整数范围的 Long 类型字段
- **无需使用**：确定不会超过安全整数范围的字段（如年龄、数量等）

---

## 五、其他解决方案对比

| 方案 | 说明 | 优点 | 缺点 |
|------|------|------|------|
| **字段级别注解**（本项目采用） | 在需要的字段上添加 `@JsonSerialize` | 精准控制，不影响其他字段 | 需要手动添加注解 |
| **全局配置** | 在 Jackson 配置中统一处理所有 Long 类型 | 一次配置，全局生效 | 可能影响不需要转换的字段 |
| **自定义序列化器** | 编写自定义序列化逻辑 | 灵活性高 | 代码量增加 |
| **前端字符串接收** | 前端使用字符串类型接收 ID | 简单直接 | 需要前端配合处理 |

---

## 六、注意事项

### 1. 前端处理

前端接收字符串类型的 ID 后，如需进行数值运算，需要手动转换：

```javascript
// 字符串 ID
const id = response.data.content.id;  // "1263130668283695104"

// 转换为数字（如果需要）
const numId = Number(id);

// 直接作为字符串使用（推荐，避免精度问题）
axios.delete("/member/passenger/delete/" + id);
```

### 2. 潜在问题

**注意**：[MemberLoginResp.java](file:///e:\源码+word文档（独家提供）\课程源码\train-master\train\member\src\main\java\com\jiawa\train\member\resp\MemberLoginResp.java) 中的 `id` 字段未使用此注解，可能存在潜在风险：

```java
public class MemberLoginResp {
    private Long id;  // 未添加 @JsonSerialize 注解
    private String mobile;
    private String token;
}
```

建议：如果 `MemberLoginResp` 也使用雪花算法生成的 ID，应添加注解。

---

## 七、总结

### 核心方案

通过在 **响应 DTO 的 Long 类型字段上添加 `@JsonSerialize(using = ToStringSerializer.class)` 注解**，将 Long 类型转换为字符串进行 JSON 序列化，避免 JavaScript 接收时的精度丢失问题。

### 方案优势

1. **精准控制**：只对需要转换的字段生效
2. **代码简洁**：只需添加一个注解
3. **兼容性好**：不影响后端业务逻辑
4. **易于维护**：注解清晰，便于理解

### 使用建议

- 所有雪花算法生成的 ID 字段必须添加此注解
- 其他可能超出 JavaScript 安全整数范围的 Long 字段建议添加
- 前端使用时优先以字符串形式处理 ID，避免类型转换
