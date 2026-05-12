# Unity 特定约定

这里有一些直接与 Unity 相关的约定。以下是几个例子：

*   私有字段以下划线开头，后跟小写字母。

*   公共字段不以任何字符开头，后跟大写字母。

*   变量不以任何字符开头，后跟小写字母。

*   默认情况下，私有变量在检视面板中不可见；但是，你可以在私有变量前添加 `[SerializeField]` 使其可序列化并在检视面板中可见。

*   默认情况下，公共变量在检视面板中可见；但是，你可以在公共变量前添加 `[HideInInspector]` 使其在检视面板中不可见，但其他脚本仍需要此变量。

*   如果任何序列化字段是从脚本中初始化的，它将以此作为默认值，但在编辑器中会被覆盖。

以下是一些代码示例。

```
[SerializeField] private float _myPrivateEditorField = 1f;
[HideInInspector] public float MyPublicHiddenField = 2f;
private float _myPrivateField = 3f;
public float MyPublicField = 4f;
```

