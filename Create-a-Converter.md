# How to create a Converter?

A converter is a class responsible of translating PHP objects. For example, the converter `typescript` is defined by the  class `/Entity/Converters/TypeScriptConverter.php`.

You can add a converter by creating a class in the `/Entity/Converters/` folder. Its name should end by "Converter". Also it must implement the `Entity/Interfaces/LanguageConverterInterface` interface.

E.g:

```php
// Entity/converters/PythonConverter.php
class PythonConverter implements LanguageConverterInterface
{
}
```

## Methods to implement:

Every methods are documented in the `LanguageConverterInterface`.

- `function getLanguageName()`: must return a `string`. This is the name of the converter. It will be the one used in the command to identity the converter. For example:

```php
    function getLanguageName()
    {
        return 'typescript';
    }
```

- `function getClassLine(ClassNode $classNode = null)`: must return a `string`. It represents the first output line of the class. For example:

```php
    function getClassLine(ClassNode $classNode = null)
    {
        if($classNode->getExtends() != null){
            return "class ". $classNode->getName() ." extends ". $classNode->getExtends()." {\n\n";
        }
        return "class ". $classNode->getName() ." {\n\n";
    }
```

will output in the generated class:

```
class Person extends Kernel {


```

- `function getAttributeLine(AttributeNode $attributeNode)`: must return a `string`. It represents the output line of an attribute. For example:

```php
    function getAttributeLine(AttributeNode $attributeNode)
    {
        return '    '.$attributeNode->getCorrespondingAccessibility(). ' ' . $attributeNode->getName().':'. $attributeNode->getCorrespondingType().";\n\n";
    }
```

will output in the generated class:

```
public static firstName:any;


```

- `function getClassEndLine(ClassNode $classNode = null)`: must return a `string`. It represents the latest line of the class. For example:

```php
    function getClassEndLine(ClassNode $classNode = null)
    {
        return "}";
    }
```

will output in the generated class:

```php
}
```

- `function getCorrespondingType(string $typeEnum)`: must return a `string`. It associates to each primitive PHP type (listed in `Entity/Enums/TypesEnum.php`) a string. For example:

```php
    function getCorrespondingType(string $typeEnum)
    {
        return function ($typeEnum) {
            switch ($typeEnum) {
                case TypesEnum::STRING:
                    return 'string';
                    break;
                case TypesEnum::INTEGER:
                    return 'number';
                default:
                    return 'any';
            }
        };
    }
```

- `function getCorrespondingAccessibility(string $accessibilityEnum)`: must return a `string`. It associates to each level of PHP accessibility (listed in `Entity/Enums/AccessibilityEnum.php`) a string. For example:

```php
    public function getCorrespondingAccessibility(string $accessibilityEnum)
    {
        return function ($accessibilityEnum) {
            switch ($accessibilityEnum) {
                case AccessibilityEnum::PUBLIC:
                    return 'public';
                case AccessibilityEnum::PUBLIC_STATIC:
                    return 'public static';
                case AccessibilityEnum::PRIVATE:
                    return 'private';
                case AccessibilityEnum::PRIVATE_STATIC:
                    return 'private static';
                case AccessibilityEnum::PROTECTED:
                    return 'protected';
                case AccessibilityEnum::PROTECTED_STATIC:
                    return 'protected static';
                default:
                    return "public";
            }
        };
    }
```

- `function getFileExtension()`: must return a `string`. This is the ouput file extension. E.g. `.ts`.
