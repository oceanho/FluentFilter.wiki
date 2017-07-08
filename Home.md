# Welcome to the FluentFilter wiki
## 基础篇
### 概念
### 第一个Filter
## 进阶篇
### Mapping
### 自定义Field
FluentFilter 目前只实现了 `EqualField<T>`，`CompareField<T>`，`FreeDomRangeField<T>`,`BetweenRangeField<T>`,`RangeField<T>`,`LikeField`,`SortField` 几种常用的Field，假若在您的项目中，这些内置的字段无法满足您的需求，您也可以自己实现自己的Field
#### 1、实现 `IField<T>` 接口
#### 2、实现您自定义 `IField<T>` 类型转换为Expression Node的Handler
## 其它杂项