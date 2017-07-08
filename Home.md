# Welcome to the FluentFilter wiki
## 基础篇
### 概念
### 第一个Filter
## 进阶篇
### Mapping
### 自定义Field
FluentFilter 目前只实现了 `EqualField<T>`，`CompareField<T>`，`FreeDomRangeField<T>`,`BetweenRangeField<T>`,`RangeField<T>`,`LikeField`,`SortField` 几种常用的Field，假若在您的项目中，这些内置的字段无法满足您的需求，您也可以根据自己的需要实现你自己的Field，自定义Field的实现需要完成以下三个步骤：
#### 1、实现 `IField<T>` 接口
#### 2、实现您自定义 `IField<T>` 类型转换为Expression Node的Handler
#### 3、将您实现的自定 Handler ，通过 FluentFileterManager.AddFilterFieldHandler(...) 添加到FluentFilter
## 其它杂项