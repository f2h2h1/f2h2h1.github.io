开发 Magento2 的模块
================================

- 这是在 magento2.4 上开发的
- magento2 的组件（components）有三种
    - modules 模块
    - themes 主题
    - language packages 语言包
- 模块 可以包含 主题 和 语言包
- 主题 原则上只包含前端代码 ~~实际上可以在phtml文件里搞各种奇技淫巧~~

## 新建模块的代码

0. 假设已经安装好 magento2
1. 新建模块的代码
2. 启用模块 和 刷新缓存

模块的路径是这样的，开发商名称和模块名称都使用 大驼峰 的形式命名
```
app/code/开发商名称/模块名称
```

默认路由是这样的
```
routeid/controller/action
```

### 最简单的例子

0. 新建模块目录 `app/code/LocalDev/HelloModule`
0. 在模块目录下新建 registration.php 并写入以下内容
    ```php
    <?php
    \Magento\Framework\Component\ComponentRegistrar::register(
        \Magento\Framework\Component\ComponentRegistrar::MODULE,
        'LocalDev_HelloModule',
        __DIR__
    );
    ```
0. 在模块目录下新建 etc 文件夹，在 etc 文件夹下新建 module.xml 并写入以下内容
    ```xml
    <?xml version="1.0"?>
    <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
        <module name="LocalDev_HelloModule" setup_version="1.0.9"></module>
    </config>
    ```
0. 新建路由，在 etc 文件夹下新建 frontend 文件夹，在 frontend 下新建 routes.xml 并写入以下内容
    ```xml
    <?xml version="1.0"?>
    <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/routes.xsd">
        <router id="standard">
            <route id="localdev" frontName="localdev">
                <module name="LocalDev_HelloModule" />
            </route>
        </router>
    </config>
    ```
    - 这是一个前台的路由，如果是后台的路由，那么需要在 etc/adminhtml 下新建 routes.xml
    - frontName 就是 route id
0. 新建 Controller 和 action
    1. 在模块目录下新建 Controller 文件夹
    1. 在 Controller 文件夹下，新建一个以控制器名称命名的文件名，例如 `Hello`
    1. 在 控制器 文件夹下，新建一个以方法名命名的文件，例如 `World.php`
    1. 在方法的文件里写入以下内容
        ```php
        <?php
        namespace LocalDev\HelloModule\Controller\Hello;
        class World extends \Magento\Framework\App\Action\Action
        {
            public function __construct(
                \Magento\Framework\App\Action\Context $context,
            ) {
                parent::__construct($context);
            }

            public function execute()
            {
                /** @var \Magento\Backend\Model\View\Result\Page $result */
                $result = $this->resultFactory->create(\Magento\Framework\Controller\ResultFactory::TYPE_PAGE);
                return $result;
            }
        }
        ```
0. 新建视图
    1. 在模块目录下新建 view 文件夹
    1. 在 view 文件夹下，新建一个 frontend 文件夹
    1. 在 frontend 文件夹下，新建一个 layout 文件夹 和 一个 templates 文件夹
    1. 在 layout 文件夹下，新建一个以路由命名的 xml 文件，例如 `localdev_hello_world.xml`
    1. 在 xml 文件里写入以下内容
        ```xml
        <?xml version="1.0"?>
        <page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
            <body>
                <referenceContainer name="content">
                    <block class="Magento\Framework\View\Element\Template" template="LocalDev_HelloModule::container.phtml" name="localdev.container"/>
                </referenceContainer>
            </body>
        </page>
        ```
    1. 在 templates 文件夹下，新建一个名为 `container.phtml` 的文件，这个文件名要和 xml 文件里的 template 属性对应
    1. 在 phtml 文件里写入以下内容
        ```php
        <?php
        /** @var \Magento\Framework\View\Element\Template $block */
        ?>
        <p><?=$block->getBaseUrl()?></p>
        ```


完整的模块目录结构是这样的
```
app
    code
        LocalDev
            HelloModule
                Controller
                    Hello
                        World.php
                etc
                    frontend
                        routes.xml
                    module.xml
                view
                    frontend
                        layout
                            localdev_hello_world.xml
                        templates
                            container.phtml
                registration.php

```

启用模块和刷新缓存后，访问这样的链接 `http://localhost-magento/localdev/hello/world` ，应该就能看到 `hello world` 的输出

<!--
前台的视图
后台的视图
lib\internal\Magento\Framework\App\FrontController.php
-->

### 启用模块 和 刷新缓存

查看启用的模块
```
php bin/magento module:status
```

启用模块
```
php bin/magento module:enable 模块名
```

禁用模块
```
php bin/magento module:disable 模块名
```

刷新缓存
```
php bin/magento cache:clean 清除缓存
php bin/magento setup:upgrade 更新数据 Upgrades the Magento application, DB data, and schema
php bin/magento setup:di:compile 编译
php bin/magento setup:static-content:deploy -f 部署静态视图文件
php bin/magento indexer:reindex 刷新全部索引
php bin/magento cache:flush 刷新缓存
```

模块的代码修改后也要刷新缓存

## 目录结构

```
app
    code 模块
        metapackage 开发商
            module 模块
                Api
                Block
                Console
                Controller
                Cron
                etc
                    areaCode
                        ... 直接写在 etc 目录下的配置是全局的，写在 areaCode 文件下的配置只在对应的 areaCode 下生效
                    di.xml
                    events.xml
                    view.xml
                    cron_groups.xml
                    crontab.xml
                    logging.xml
                    module.xml
                    acl.xml
                    config.xml
                    routes.xml
                    system.xml
                    db_schema_whitelist.json
                    db_schema.xml
                    menu.xml
                    resources.xml
                    widget.xml
                    schema.graphqls
                Helper
                Model
                    Indexer
                Observer
                Plugin
                Setup
                Test
                    Fixture
                    Mftf
                    Unit
                Ui
                view
                    areaCode 区域代码 就是 frontend adminhtml 这种
                        layout
                            *.xml
                            这个目录下的 xml 文件是布局配置文件
                            这些 xml 的文件名是对应路由的，也就是和路由名称一样
                        page_layout
                            这个目录下的 xml 文件就是页面布局文件，文件名就是布局id
                        ui_component 也是放 xml 文件，但还不知道有什么用
                            这里的 xml 文件可以在 layout 里引用
                        templates
                            *.phtml
                        web
                            css
                            fonts
                            images
                            js
                                action
                                model
                                view
                                    这个文件夹下的 js 就是前端的 component ，继承自 magento2 的 uiComponent
                                    这个文件夹下的 js 应该实和 template 里的 html 文件一一对应的，
                                    但也可以在 js 里修改模板的路径
                                *.js 直接放在 js 目录下的通常是 jq 的 widget
                            template
                                这里放的是 html 文件
                                这些 html 文件通常是 ko 的模板
                                component 通过 ajax 获取这些模板
                        layouts.xml 用于声明有哪些布局
                        requirejs-config.js 用来声明 requirejs 的配置，例如 js 的加载顺序
                i18n
                其它的文件夹
                    ViewModel
                    CustomerData
                composer.json
                registration.php
    design 主题
        areaCode 区域代码， frontend 是前台， adminhtml 是后台
            开发商
                主题 -> 优先级是高于 模块 里的文件
                    开发商_模块名 -> 和 模块里的 view 文件夹是一样的
                    etc
                    view
                    web
                        css
                        fonts
                        images
                        js
                        template
                    media
                    composer.json
                    registration.php
                    theme.xml
    etc 全局配置
    i18n 语言包
bin
    magento
dev
generated
lib
    internal
    web
phpserver
pub
    static
    cron.php
    get.php
    health_check.php
    index.php
    static.php
setup
var
vendor
composer.json
```

## 新建模型

0. 新建或在 db_schema.xml 文件里添加
    ```xml
    <?xml version="1.0"?>
    <schema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Setup/Declaration/Schema/etc/schema.xsd">
        <table name="test_model" resource="default" engine="innodb" comment="Test Model">
            <column xsi:type="int" name="entity_id" nullable="false" identity="true"/>
            <column xsi:type="int" name="customer_id" nullable="false" comment="customer_id"/>
            <column xsi:type="varchar" name="type" nullable="false" length="64" comment="type"/>
            <constraint xsi:type="primary" referenceId="PRIMARY">
                <column name="entity_id"/>
            </constraint>
        </table>
    </schema>
    ```
    - setup 脚本将会被淘汰， https://developer.adobe.com/commerce/php/development/components/declarative-schema/configuration/
0. 新建 resource model
    - 在模块目录 model/ResourceModel 文件夹下新建 TestModel.php

    ```php
    <?php
    namespace Vendor\Extension\Model\ResourceModel;

    use Magento\Framework\Model\ResourceModel\Db\AbstractDb;

    class TestModel extends AbstractDb
    {
        const TABLE_NAME = 'test_model';

        protected function _construct()
        {
            $this->_init(self::TABLE_NAME, 'entity_id');
        }
    }
    ```

0. 新建 model
    - 在模块目录 model 文件夹下新建 TestModel.php

    ```php
    <?php
    namespace Vendor\Extension\Model;

    use Magento\Framework\Model\AbstractModel;

    class TestModel extends AbstractModel
    {
        protected function _construct()
        {
            $this->_init(Vendor\Extension\Model\ResourceModel\TestModel::class);
        }
    }
    ```

0. 新建 collection
    - 在模块目录 model/ResourceModel/TestModel 文件夹（这里的 TestModel 对应的是模型名）下新建 Collection.php

    ```php
    <?php
    namespace Vendor\Extension\Model\ResourceModel\TestModel;

    use Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection;

    class Collection extends AbstractCollection
    {
        protected function _construct()
        {
            $this->_init(Vendor\Extension\Model\TestModel::class, Vendor\Extension\Model\ResourceModel\TestModel::class);
        }
    }
    ```

0. 然后运行这句新建 db_schema_whitelist.json
    ```
    php bin/magento setup:db-declaration:generate-whitelist --module-name=Extension
    ```

0. 最后运行这句就能新建一个对应的表了
    ```
    php bin/magento setup:upgrade
    ```

- Magento的 模型系统 分为四部分
    - 模型 (Model)
    - 资源模型 (ResourceModel)
    - 集合 (Collection)
    - 工厂 (Factory)
- 模型是一个抽象的对象
- 资源模型会对应数据库里的表，模型的增删查改通过资源模型进行，例如 资源模型->save(模型)
- 集合就是模型的集合，一些查询操作也是在集合里进行
- 工厂用于创建模型或集合，工厂类一般是由 magento2 自动生成的，用编译的命令 php bin/magento setup:di:compile

### 修改已存在的表
修改 db_schema.xml
生成 db_schema_whitelist.json

## EAV

EAV（实体 - 属性 - 值）
entity attribute value

保存 eav 属性的表
```
eav_attribute 保存 eav 的属性
eav_entity_type 保存 eav 的类
SELECT * FROM eav_entity_type

输出某个 eav 类的全部 eav 属性
SELECT * FROM eav_attribute
WHERE entity_type_id  = (
    SELECT entity_type_id FROM eav_entity_type
    WHERE entity_table = 'catalog_product_entity' LIMIT 1
)
```

eav 的五种属性
```
varchar
int
text
datetime
decimal
```

常见的 eav 类，可以在这个表里看到 eav_entity_type
```
catalog_category_entity
catalog_product_entity
customer_entity
customer_address_entity
```

eav 的值保存在这类表中
```
类名_entity
类名_varchar
类名_int
类名_text
类名_datetime
类名_decimal
```

一次输出 eav 对象全部属性的 sql ，用于一般的 eav 对象
```php
$entityId = '3893';
$entityTabel = 'customer_entity';
$eavTable = [
    'varchar',
    'int',
    'text',
    'datetime',
    'decimal',
];

$eavTpl = <<<'EOF'
(SELECT `t`.`value_id`,
         `t`.`value`,
         `t`.`attribute_id`,
         `a`.`attribute_code`,
         '%s' as `type`
FROM `%s` AS `t`
INNER JOIN `eav_attribute` AS `a`
    ON a.attribute_id = t.attribute_id
WHERE (entity_id = @entity_id))
EOF;
$eavSql = join('UNION ALL', array_map(function($item) use ($eavTpl, $entityTabel) {
    return sprintf($eavTpl, $item, $entityTabel . '_' . $item);
}, $eavTable));
$eavSql = 'select * from (' . $eavSql . ') as temptable order by attribute_code';

$entityTpl = <<<'EOF'
select
    *,
    @entity_id := entity_id
from %s
where entity_id = %s
limit 1;
EOF;
$entitySql = sprintf($entityTpl, $entityTabel, $entityId);

$retSql = $entitySql . PHP_EOL . $eavSql . ';';

echo $retSql;
```

一次输出 eav 对象全部属性的 sql ，用于 product 和 category 的
```php
$entityId = '3893';
$entityTabel = 'catalog_product_entity'; // catalog_category_entity
$eavTable = [
    'varchar',
    'int',
    'text',
    'datetime',
    'decimal',
];

$eavTpl = <<<'EOF'
(SELECT `t`.`value_id`,
         `t`.`value`,
         `t`.`store_id`,
         `t`.`attribute_id`,
         `a`.`attribute_code`,
         '%s' as `type`
FROM `%s` AS `t`
INNER JOIN `eav_attribute` AS `a`
    ON a.attribute_id = t.attribute_id
WHERE (row_id = @row_id))
EOF;
$eavSql = join('UNION ALL', array_map(function($item) use ($eavTpl, $entityTabel) {
    return sprintf($eavTpl, $item, $entityTabel . '_' . $item);
}, $eavTable));
$eavSql = 'select * from (' . $eavSql . ') as temptable order by attribute_code';

$entityTpl = <<<'EOF'
select
    *,
    @row_id := row_id
from %s
where entity_id = %s and UNIX_TIMESTAMP(NOW()) >= created_in AND UNIX_TIMESTAMP(NOW()) < updated_in
order by row_id desc;
EOF;
$entitySql = sprintf($entityTpl, $entityTabel, $entityId);

$retSql = $entitySql . PHP_EOL . $eavSql . ';';

echo $retSql;
```

<!--

用于排除一些 attribute
select * from (
...
) as tt
where attribute_code not in (
    'description',
    'short_description',
);

-->


### 增加 eav 属性

#### 通过后台新建

`catalog_product_entity` 的 eav 属性可以通过 product 的设置页新建

#### 通过模块里的 setup 新建

- 参考这个文档 https://experienceleague.adobe.com/en/docs/commerce-learn/tutorials/backend-development/add-product-attribute
- 在模块里的 setup 文件夹下新建 InstallData.php 或 AddClothingMaterial.php
    - app/code/Learning/ClothingMaterial/Setup/InstallData.php
        - 这种方式， etc/module.xml 里必须有  setup_version="0.0.1" 才会生效
    - app/codeLearning/ClothingMaterial/Setup/Patch/Data/AddClothingMaterial.php
        - 这种方式，只要 upgrade 都会生效，但重复创建属性可能会导致 upgrade 是报错
        - setup:upgrade 跑完之后 patch_list 表会有记录的，如果有记录，下次 setup:upgrade 就不会跑了 <!-- 似乎这种方式更好？ -->
- 新建好对应文件后，运行一次 upgrade 命令，后台的配置页面就自动有对应的属性设置了

app/code/Learning/ClothingMaterial/Setup/InstallData.php
```php
<?php
declare(strict_types=1);

namespace Learning\ClothingMaterial\Setup;

use Magento\Catalog\Model\Product;
use Magento\Eav\Model\Entity\Attribute\ScopedAttributeInterface;
use Magento\Framework\Setup\InstallDataInterface;
use Magento\Framework\Setup\ModuleContextInterface;
use Magento\Framework\Setup\ModuleDataSetupInterface;

class InstallData implements InstallDataInterface
{
    protected $eavSetupFactory;

    public function __construct(
        \Magento\Eav\Setup\EavSetupFactory $eavSetupFactory
    )
    {
        $this->eavSetupFactory = $eavSetupFactory;
    }

    /**
     * @param ModuleDataSetupInterface $setup
     * @param ModuleContextInterface $context
     * {@inheritDoc}
     *
     * @SuppressWarnings(PHPMD.CyclomaticComplexity)
     * @suppressWarnings(PHPMD.ExessiveMethodLength)
     * @SuppressWarnings(PHPMD.NPathComplexity)
     */
    public function install(ModuleDataSetupInterface $setup, ModuleContextInterface $context)
    {
        $eavSetup = $this->eavSetupFactory->create();
        $eavSetup->addAttribute(
            Product::ENTITY,
            'app_only',
            [
                'group'         => 'General',
                'type'          => 'int',
                'label'         => 'App Only',
                'input'         => 'boolean',
                'source'        => \Magento\Eav\Model\Entity\Attribute\Source\Boolean::class,
                'required'      => false,
                'sort_order'    => 50,
                'global'        => ScopedAttributeInterface::SCOPE_GLOBAL,
                'is_used_in_grid'               => false,
                'is_visible_in_grid'            => false,
                'is_filterable_in_grid'         => false,
                'visible'                       => true,
                'is_html_allowed_on_frontend'   => true,
                'visible_on_front'              => true,
            ]
        );
    }
}
```

app/codeLearning/ClothingMaterial/Setup/Patch/Data/AddClothingMaterial.php
```php
<?php
namespace Learning\ClothingMaterial\Setup\Patch\Data;

use Magento\Eav\Setup\EavSetupFactory;
use Magento\Eav\Model\Entity\Attribute\ScopedAttributeInterface;
use Magento\Framework\Exception\LocalizedException;
use Magento\Framework\Setup\Patch\DataPatchInterface;
use Magento\Framework\Setup\ModuleDataSetupInterface;
use Learning\ClothingMaterial\Model\Attribute\Frontend\Material as Frontend;
use Learning\ClothingMaterial\Model\Attribute\Source\Material as Source;
use Learning\ClothingMaterial\Model\Attribute\Backend\Material as Backend;
use Magento\Catalog\Model\Product;

class AddClothingMaterial implements DataPatchInterface
{
    /**
     * @var ModuleDataSetupInterface
     */
    private $moduleDataSetup;
    /**
     * @var EavSetupFactory
     */
    private $eavSetupFactory;

    /**
     * AddInstallmentProductAttributes constructor.
     * @param ModuleDataSetupInterface $moduleDataSetup
     * @param EavSetupFactory $eavSetupFactory
     */
    public function __construct(
        ModuleDataSetupInterface $moduleDataSetup,
        EavSetupFactory $eavSetupFactory
    ) {
        $this->moduleDataSetup = $moduleDataSetup;
        $this->eavSetupFactory = $eavSetupFactory;
    }

    /**
     * @return array|string[]
     */
    public static function getDependencies()
    {
        return [];
    }

    /**
     * @return array|string[]
     */
    public function getAliases()
    {
        return [];
    }

    /**
     * @inheritDoc
     */
    public function apply()
    {
        $eavSetup = $this->eavSetupFactory->create(['setup' => $this->moduleDataSetup]);

        try {
            $eavSetup->addAttribute(
            Product::ENTITY,
            'clothing_material',
            [
                'group'         => 'General',
                'type'          => 'varchar',
                'label'         => 'Clothing Material',
                'input'         => 'select',
                'source'        => Source::class,
                'frontend'      => Frontend::class,
                'backend'       => Backend::class,
                'required'      => false,
                'sort_order'    => 50,
                'global'        => ScopedAttributeInterface::SCOPE_GLOBAL,
                'is_used_in_grid'               => false,
                'is_visible_in_grid'            => false,
                'is_filterable_in_grid'         => false,
                'visible'                       => true,
                'is_html_allowed_on_frontend'   => true,
                'visible_on_front'              => true,
            ]
            );
        } catch (LocalizedException $e) {
        } catch (\Zend_Validate_Exception $e) {
        }
    }
}

```

<!--

eav 的缓存

php bin/magento cache:status
php bin/magento config:show dev/caching/cache_user_defined_attributes

eav_attribute
eav_attribute_group
eav_attribute_label
eav_attribute_option
eav_attribute_option_value
eav_attribute_set
eav_entity_attribute

eav_entity ？
    此表是用来记录和生成所有 EAV 实体的统一ID的，但在 Magento 2 的实际操作中，它已经被废弃，内容为空。产品、客户等实体数据已不再通过它进行统一管理
eav_entity_store ？

eav_form_element       
eav_form_fieldset      
eav_form_fieldset_label
eav_form_type          
eav_form_type_entity   


/** @var \Magento\Catalog\Model\ResourceModel\Product $productResource */
$eavAttributeValue = $productResource->getAttributeRawValue($productId, 'eav_attribute', $storeId);

-->

<!--

修改 product 配置页里，某一项的选项框

通过 di.xml 文件修改这个虚拟类的参数
    Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Pool
    类似于这样
    <virtualType name="Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\Pool" type="Magento\Ui\DataProvider\Modifier\Pool">
        <arguments>
            <argument name="modifiers" xsi:type="array">
                <item name="Message" xsi:type="array">
                    <item name="class" xsi:type="string">Vendor\Extension\Ui\DataProvider\Product\Form\Modifier\Message</item>
                    <item name="sortOrder" xsi:type="number">20</item>
                </item>
            </argument>
        </arguments>
    </virtualType>
    <type name="Vendor\Extension\Ui\DataProvider\Product\Form\Modifier\Message">
        <arguments>
            <argument name="scopeName" xsi:type="string">product_form.product_form</argument>
        </arguments>
    </type>
在 对象的 modifyMeta 方法引入其它js
app/code/Vendor/Extension/Ui/DataProvider/Product/Form/Modifier/Message.php
<?php
declare(strict_types=1);

namespace Vendor\Extension\Ui\DataProvider\Product\Form\Modifier;

use Magento\Catalog\Model\Locator\LocatorInterface;
use Magento\Catalog\Ui\DataProvider\Product\Form\Modifier\AbstractModifier;
use Magento\Framework\Stdlib\ArrayManager;
use Magento\Ui\Component\Form\Element\Checkbox;
use Magento\Framework\App\Config\ScopeConfigInterface;
use Magento\Store\Model\ScopeInterface;
use Magento\Ui\Component\Form\Field;

class Message extends AbstractModifier
{
    const FIELD_DELIVERY = 'message';

    /**
     * @var ArrayManager
     */
    private $arrayManager;

    /**
     * @param ArrayManager $arrayManager
     */
    public function __construct(
        ArrayManager $arrayManager,
    ) {
        $this->arrayManager = $arrayManager;
    }

    public function modifyData(array $data)
    {
        return $data;
    }

    public function modifyMeta(array $meta)
    {
        if (!$this->getGroupCodeByField($meta, self::FIELD_DELIVERY)) {
            return $meta;
        }

        $config = [
            'component' => 'Vendor_Extension/js/components/message', // 这个位置的js文件在 Vendor/Extension/view/**/web/js/components/message.js **表示作用域，例如 adminhtml base frontend
            'visible' => false,
            '_cid' => '', // 这里可以向 js 的组件传递参数
        ];

        $path = $this->arrayManager->findPath(self::FIELD_DELIVERY, $meta);
        $meta = $this->arrayManager->merge($path . static::META_CONFIG_PATH, $meta, $config);

        return $meta;
    }
}

Vendor/Extension/view/**/web/js/components/message.js
define([
    'jquery',
    'Magento_Ui/js/form/element/date', // 这是原本的组件，不同类型的组件这里都不一样
    'uiRegistry',
    'Magento_Ui/js/lib/view/utils/async',
], function($, Abstract, registry, $async) {
    'use strict';
    return Abstract.extend({
        defaults: {
            _cid: '',
        },
        initialize: function() {
            return this;
        },
        onShiftedValueChange: function(shiftedValue) {
        },
        onValueChange: function(value) {
        },
    });
});

abstract
date
select
single-checkbox


-->

## 新建命令

0. 在模块目录下 etc/di.xml 加上以下内容
    ```xml
    <type name="Magento\Framework\Console\CommandList">
        <arguments>
            <argument name="commands" xsi:type="array">
                <item name="exampleSayHello" xsi:type="object">Vendor\Extension\Console\SayHello</item>
            </argument>
        </arguments>
    </type>
    ```
    - 如果是多条命令， item 可以多写几条
    - item 的值是运行命令的类的命名空间

0. 在模块目录里新建一个文件夹 Console ，在这个新建的文件夹里新建一个文件 SayHello.php 并写入以下内容
    ```php
    <?php
    namespace Vendor\Extension\Console;

    use Symfony\Component\Console\Command\Command;
    use Symfony\Component\Console\Input\InputInterface;
    use Symfony\Component\Console\Output\OutputInterface;
    use Symfony\Component\Console\Input\InputOption;

    class SayHello extends Command
    {
        const NAME = "name";

        protected function configure()
        {
            $options = [
                new InputOption(self::NAME, null, InputOption::VALUE_REQUIRED, 'a description text')
            ];

            $this->setName("example:sayhello") // 命令的名字
                ->setDescription('example description') // 命令的描述
                ->setDefinition($options);
            parent::configure();
        }

        protected function execute(InputInterface $input, OutputInterface $output)
        {
            if ($name = $input->getOption(self::NAME)) {
                $output->writeln('hello ' . $name);
            } else {
                $output->writeln('hello world');
            }
        }
    }
    ```
    - configure 方法里的 setName 就是设置命令的运行名称，例如上面的例子，的运行命令就是 `php bin/magento example:sayhello`

0. 运行这句命令 `php bin/magento setup:upgrade` 更新数据
0. 可以尝试运行这条命令 `php bin/magento list` ，看看能不能找到新加的命令
0. 最后运行上面新加的命令 `php bin/magento example:sayhello`

参考 https://developer.adobe.com/commerce/php/development/cli-commands/custom/

## 新建 rest 的接口

新建 etc\webapi.xml
```xml
<route url="/V1/gtm-layer/mine/quote-item-data" method="POST">
    <service class="Vendor\Extension\Api\GtmCartRepositoryInterface" method="getQuoteItemData"/>
    <resources>
        <resource ref="self" />
    </resources>
    <data>
        <parameter name="itemId">%item_id%</parameter>
        <parameter name="qty">%qty%</parameter>
    </data>
</route>
```
- data 标签里的参数是可以不要的
- `<resource ref="self" />` 需要登录才能调用
- `<resource ref="anonymous" />` 不用登录也能调用

新建 app\code\Vendor\Extension\Api\GtmCartRepositoryInterface.php
```php
<?php
namespace Vendor\Extension\Api;

interface GtmCartRepositoryInterface
{
    /**
     * @param string $itemId
     * @param int $qty
     * @return array
     * @throws \Magento\Framework\Webapi\Exception
     */
    public function getQuoteItemData($itemId, $qty = 0);
}
```

新建 app\code\Vendor\Extension\Model\GtmCartRepository.php
```php
<?php
namespace Vendor\Extension\Model;

class GtmCartRepository implements GtmCartRepositoryInterface
{
    public function getQuoteItemData($itemId, $qty = 0)
    {
        return [];
    }
}
```

如果是新模块则需要运行一次 setup:upgrade 才能生效。
如果是旧模块则需要运行一次 cache:clear 就能生效。

调用的例子
```shell
curl -X POST https://dev.magento.com/rest/en_US/V1/gtm-layer/mine/quote-item-data -k -H "Content-Type: application/json" -d '{"productIds":["3893"]}'

curl -X POST https://dev.magento.com/rest/en_US/V1/gtm-layer/mine/quote-item-data -k -H "Content-Type: application/json" -d '{"itemId":3893,qty:1}'
```

## 新建 GraphQl 的接口

0. 在模块目录 etc 下新建一个文件 schema.graphqls 并写入以下内容
    ```
        type Query
        {
            CustomGraphql (
                username: String @doc(description: "Email Address/Mobile Number")
                password: String @doc(description: "Password")
                websiteId: Int = 1 @doc (description: "Website Id")
            ): CustomGraphqlOutput @resolver(class: "Vendor\\Extension\\Model\\Resolver\\CustomGraphql") @doc(description:"Custom Module Datapassing")
        }
        type CustomGraphqlOutput
        {
            customer_id: Int
            type: String
            type_id: Int
        }
    ```
    - CustomGraphql 是请求的参数
    - CustomGraphqlOutput 是返回的参数
    - @resolver 是处理请求的类

0. 在模块目录 Model 下新建一个文件夹 Resolver ，然后再在这个文件夹里新建一个类文件 CustomGraphql.php 并写入以下内容

    ```php
    <?php
    namespace Vendor\Extension\Model\Resolver;

    use Magento\Framework\GraphQl\Config\Element\Field;
    use Magento\Framework\GraphQl\Exception\GraphQlInputException;
    use Magento\Framework\GraphQl\Query\ResolverInterface;
    use Magento\Framework\GraphQl\Schema\Type\ResolveInfo;

    class CustomGraphql implements ResolverInterface
    {
        /**
        * @param Field $field
        * @param \Magento\Framework\GraphQl\Query\Resolver\ContextInterface $context
        * @param ResolveInfo $info
        * @param array|null $value
        * @param array|null $args
        * @return array|\Magento\Framework\GraphQl\Query\Resolver\Value|mixed
        * @throws GraphQlInputException
        */
        public function resolve(
            Field $field,
            $context,
            ResolveInfo $info,
            array $value = null,
            array $args = null)
        {
            if (!isset($args['username']) || !isset($args['password']) || !isset($args['websiteId'])||
                empty($args['username']) || empty($args['password']) || empty($args['websiteId']))
            {
                throw new GraphQlInputException(__('Invalid parameter list.'));
            }
            $output = [];
            $output['customer_id'] = 123;
            $output['type'] = 'type';
            $output['type_id'] = 321;
        
            return $output ;
        }
    }
    ```
    - $output 的内容需要和 schema.graphqls 里定义的返回参数一致

0. 运行这句命令 `php bin/magento setup:upgrade` 更新数据
    - 在开发模式下 `php bin/magento c:c` 就能使 schema.graphqls 的修改生效

0. 用这句 curl 命令尝试请求
    ```
    graphqlquery=$(cat <<- EOF
    query {
        CustomGraphql(username: 123, password: "asd", websiteId: 321) {
            customer_id
            type
            type_id
        }
    }
    EOF
    );
    graphqlquery=$(echo -n $graphqlquery | php -r '$data=file_get_contents("php://stdin");print(json_encode($data));');
    graphqlquery='{"query":'$graphqlquery',"variables":{},"operationName":null}';
    curl 'http://localhost-magento/graphql' \
    -H 'accept: application/json' \
    -H 'content-type: application/json' \
    --data-raw "$graphqlquery" \
    --compressed \
    --insecure -s -k
    ```
    - 如无意外应该能返回类似这样的数据
    ```
    {
        "data": {
            "CustomGraphqlOutput": {
                "customer_id": 123,
                "type": "asd",
                "type_id": 321
            }
        }
    }
    ```

0. 可以用这句 curl 命令来查看当前 magento 项目的 graphql 文档
    ```
    graphqlquery=$(cat <<- EOF
    query IntrospectionQuery {
        __schema {
            queryType {
                name
            }
            mutationType {
                name
            }
            subscriptionType {
                name
            }
            types {
                ...FullType
            }
            directives {
                name
                description
                locations
                args {
                    ...InputValue
                }
            }
        }
    }
    fragment FullType on __Type {
        kind
        name
        description
        fields(includeDeprecated: true) {
            name
            description
            args {
                ...InputValue
            }
            type {
                ...TypeRef
            }
            isDeprecated
            deprecationReason
        }
        inputFields {
            ...InputValue
        }
        interfaces {
            ...TypeRef
        }
        enumValues(includeDeprecated: true) {
            name
            description
            isDeprecated
            deprecationReason
        }
        possibleTypes {
            ...TypeRef
        }
    }
    fragment InputValue on __InputValue {
        name
        description
        type {
            ...TypeRef
        }
        defaultValue
    }
    fragment TypeRef on __Type {
        kind
        name
        ofType {
            kind
            name
            ofType {
                kind
                name
                ofType {
                    kind
                    name
                    ofType {
                        kind
                        name
                        ofType {
                            kind
                            name
                            ofType {
                                kind
                                name
                                ofType {
                                    kind
                                    name
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    EOF
    );
    graphqlquery=$(echo -n $graphqlquery | php -r '$data=file_get_contents("php://stdin");print(json_encode($data));');
    graphqlquery='{"query":'$graphqlquery',"variables":{},"operationName":null}';
    curl 'http://localhost-magento/graphql' \
    -H 'accept: application/json' \
    -H 'content-type: application/json' \
    --data-raw "$graphqlquery" \
    --compressed \
    --insecure -s -k
    ```

0. graphql 里只有这个文件夹下的异常能显示出来，其它的异常都是显示 server error
    - vendor\magento\framework\GraphQl\Exception
0. 如果要自定义异常，最好继承 grapqhl 里原本的异常，或实现这个接口 \GraphQL\Error\ClientAware
    - 关键还是这个接口 \GraphQL\Error\ClientAware
0. graphql 接口大概的执行位置
    - vendor\magento\module-graph-ql\Controller\GraphQl.php
    - vendor\webonyx\graphql-php\src\Executor\ReferenceExecutor.php doExecute
    - vendor\webonyx\graphql-php\src\Executor\ReferenceExecutor.php executeOperation
    - vendor\webonyx\graphql-php\src\Executor\ReferenceExecutor.php resolveField
    - vendor\webonyx\graphql-php\src\Executor\ReferenceExecutor.php resolveOrError

0. 可以用类似这样的方式直接执行 graphql 的查询
    ```php
    try {
        // 引入 magento2 的引导文件
        require __DIR__ . '/app/bootstrap.php';
        // 创建一个应用对象
        $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
        // 获取一个对象管理器
        $objectManager = $bootstrap->getObjectManager();

        // 如果出现这种错误 area code is not set ，则加上这两句， area 的值可以根据实际场景修改
        $state = $objectManager->get(\Magento\Framework\App\State::class);
        $state->setAreaCode(\Magento\Framework\App\Area::AREA_GRAPHQL);

        // app\code\Magento\Authorization\Model\UserContextInterface.php

        /** @var \Magento\Framework\GraphQl\Schema\SchemaGeneratorInterface */
        $schemaGenerator = $objectManager->get(\Magento\Framework\GraphQl\Schema\SchemaGeneratorInterface::class);

        $source = ''; // 这个位置填 graphql 的 查询语句
        // $source = <<<EOF
        //     {
        //     currency {
        //         available_currency_codes
        //         base_currency_code
        //         base_currency_symbol
        //         default_display_currecy_code
        //         default_display_currecy_symbol
        //         default_display_currency_code
        //         default_display_currency_symbol
        //         exchange_rates {
        //         currency_to
        //         rate
        //         }
        //     }
        //     }
        // EOF;

        $rootValue = null;

        $contextValue = new class implements \Magento\GraphQl\Model\Query\ContextInterface {
            public function getUserId(): ?int {
                return 123;
            }
            public function getUserType(): ?int {
                return \Magento\Authorization\Model\UserContextInterface::USER_TYPE_CUSTOMER;
            }
            public function getExtensionAttributes(): \Magento\GraphQl\Model\Query\ContextExtensionInterface {
                return new class implements \Magento\GraphQl\Model\Query\ContextExtensionInterface {

                    private $store;
                    private $isCustomer;
                    private $customerGroupId;

                    public function __construct()
                    {
                        /** @var \Magento\Customer\Model\CustomerFactory */
                        $customerFactory = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Customer\Model\CustomerFactory::class);
                        // $customer = $customerFactory->create()->loadByEmail($email);
                        // $customer->getGroupId();

                        /** @var \Magento\Store\Model\StoreManager */
                        $storeManager = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Store\Model\StoreManager::class);
                        $storeManager->getStore();

                        $this->setStore($storeManager->getStore());
                        $this->setIsCustomer(false);
                        $this->setCustomerGroupId(null);
                    }

                    public function getStore()
                    {
                        return $this->store;
                    }

                    public function setStore(\Magento\Store\Api\Data\StoreInterface $store)
                    {
                        $this->store = $store;
                        return $this;
                    }

                    public function getIsCustomer()
                    {
                        return $this->isCustomer;
                    }

                    public function setIsCustomer($isCustomer)
                    {
                        $this->isCustomer = $isCustomer;
                        return $this;
                    }

                    public function getCustomerGroupId()
                    {
                        return $this->customerGroupId;
                    }

                    public function setCustomerGroupId($customerGroupId)
                    {
                        $this->customerGroupId = $customerGroupId;
                        return $this;
                    }
                };
            }
        };


        $variables = [];
        $result = \GraphQL\GraphQL::executeQuery($schemaGenerator->generate(), $source, $rootValue, $contextValue, $variables);
        $output = $result->toArray();
        echo json_encode($output);

        // 这种方式也可以
        // $variables = [];
        /** @var \Magento\Framework\GraphQl\Query\QueryProcessor */
        // $queryProcessor = $objectManager->get(\Magento\Framework\GraphQl\Query\QueryProcessor\Interceptor::class);
        // $result = $queryProcessor->process($schemaGenerator->generate(), $source, $contextValue, $variables);
        // var_dump($result);

    } catch (\Throwable $e) {
        echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
        echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
    }

    ```

0. 通过账号密码生成用于请求的 token
    ```graphql
    mutation Login {
        generateCustomerToken(email: "test.test.test@test.com", password: "12345678") {
            token
            __typename
        }
    }
    ```

0. 通过 js 发起 graphql 请求
    - 原生 js
    ```js
    (function(){
        const query = `
        query {
            customer {
                email
                firstname
                lastname
            }
        }
        `;
        fetch(`${window.location.origin}/graphql`, {
            method: 'POST', // 如果不是 mutation 类型的请求，这个位置可以改成 GET
            // headers: { // 登录的 token 加载这个位置，如果在网页里登录了，就不需要
            //   'authorization': 'Bearer jh1i138qywjx97yzskkji15v6oxyp2an'
            // },
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({ query: query })
        })
        .then(response => response.json())
        .then(data => console.log(data))
        .catch(error => console.error('Error:', error));
    })()
    ```
    - jQuery
    ```js
    (function(){
        const query = `
        query {
            customer {
                email
                firstname
                lastname
            }
        }
        `;
        jQuery.ajax({
            url: `${window.location.origin}/graphql`,
            type: "POST", // 如果不是 mutation 类型的请求，这个位置可以改成 GET
            contentType: "application/json",
            data: `{"query":${JSON.stringify(query)}}`,
            success: function(data){
                console.log(data);
            }
        });
    })();
    ```
    - jQuery + require
    ```js
    (function(){
        require(['jquery'], function($) {
            const query = `
            query {
                customer {
                    email
                    firstname
                    lastname
                }
            }
            `;
            $.ajax({
                url: `${window.location.origin}/graphql`,
                type: "POST", // 如果不是 mutation 类型的请求，这个位置可以改成 GET
                contentType: "application/json",
                data: `{"query":${JSON.stringify(query)}}`,
                success: function(data){
                    console.log(data);
                }
            });
        });
    })();
    ```

0. 通过命令行生成用于请求的 token
    ```php
    try {
        // 引入 magento2 的引导文件
        require __DIR__ . '/app/bootstrap.php';
        // 创建一个应用对象
        $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
        // 获取一个对象管理器
        $objectManager = $bootstrap->getObjectManager();
        
        // 如果出现这种错误 area code is not set ，则加上这两句， area 的值可以根据实际场景修改
        $areaCode = \Magento\Framework\App\Area::AREA_GRAPHQL;
        $objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
        $objectManager->configure(
            $objectManager
                ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
                ->load($areaCode)
        );

        $eventManager = $objectManager->get(\Magento\Framework\Event\ManagerInterface::class);
        $tokenParametersFactory = $objectManager->get(\Magento\Integration\Model\UserToken\UserTokenParametersFactory::class);
        $tokenIssuer = $objectManager->get(\Magento\Integration\Api\UserTokenIssuerInterface::class);
        $storeManager = $objectManager->get(\Magento\Store\Model\StoreManager::class);

        $email = ''; // 这个位置填 customer 的 邮箱
        /** @var \Magento\Customer\Model\CustomerFactory */
        $customerFactory = $objectManager->get(\Magento\Customer\Model\CustomerFactory::class);
        $customer = $customerFactory->create()->setWebsiteId($storeManager->getStore()->getWebsiteId())->loadByEmail($email);
        $customerDataObject = $customer->getDataModel();

        $eventManager->dispatch('customer_login', ['customer' => $customerDataObject]);
        $context = new \Magento\Integration\Model\CustomUserContext(
            (int)$customerDataObject->getId(),
            \Magento\Integration\Model\CustomUserContext::USER_TYPE_CUSTOMER
        );
        $params = $tokenParametersFactory->create();
        echo $tokenIssuer->create($context, $params);

    } catch (\Throwable $e) {
        echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
        echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
    }
    ```

0. 通过数据库生成用于请求的 token
    - graphql 的 token 保存在这个表里 oauth_token
    - 在数据库里运行这三句，就能直接生成 token 了
        ```sql
        SELECT
            @customer_id := entity_id
        FROM `customer_entity`
        WHERE (email = 'test.test.test@test.com');

        INSERT INTO oauth_token
        (consumer_id,admin_id,customer_id,`type`,token,secret,verifier,callback_url,revoked,authorized,user_type,created_at,partner_id)
        VALUES
        (NULL,NULL,@customer_id,'access',REPLACE(UUID(), '-', ''),REPLACE(UUID(), '-', ''),NULL,'',0,0,3,now(),NULL);

        select *
        from oauth_token
        where customer_id = @customer_id
        order by created_at desc
        limit 1;
        ```

<!--

select
    entity_id,
    consumer_id,
    admin_id,
    customer_id,
    type,
    token,
    verifier,
    callback_url,
    revoked,
    authorized,
    user_type,
    created_at,
    partner_id
from oauth_token
where customer_id = (SELECT
            entity_id
        FROM `customer_entity`
        WHERE (email = 'test.test.test@test.com') limit 1)
order by created_at desc


toekn 在后台这个位置找到
后台 → System → Integrations → 用户名（要列出全部记录） → Integration Info → Integration Details → Access Token


{
  currency {
    available_currency_codes
    base_currency_code
    base_currency_symbol
    default_display_currecy_code
    default_display_currecy_symbol
    default_display_currency_code
    default_display_currency_symbol
    exchange_rates {
      currency_to
      rate
    }
  }
}

用 get 的方式，发送的 graphql 请求，get的话可以让 http 缓存，
graphqlquery=$(cat <<- EOF
query {
  customer {
    email
    firstname
    lastname
  }
}
EOF
);
graphqlquery=$(echo -n $graphqlquery | php -r 'print(http_build_query(["query"=>file_get_contents("php://stdin")]));');
curl 'http://localhost-magento/graphql?'$graphqlquery \
    -H 'accept: application/json' \
    -H 'content-type: application/json' \
    -H 'authorization: Bearer 214dee33a45a11eeae4800e04c947949' \
    --data-raw "$graphqlquery" \
    --compressed \
    --insecure -s -k

curl -v 'http://localhost-magento/graphql' \
  -H 'authorization: Bearer wmzjko9zdrjsxwcsn4v9aygggfj87wtb' \
  -H 'accept: */*' \
  -H 'content-type: application/json' \
  --data-raw '{"query":"\n query {\n customer {\n email\n firstname\n lastname\n } \n }"}'

curl 'http://localhost-magento/graphql' \
  -H 'authorization: Bearer wmzjko9zdrjsxwcsn4v9aygggfj87wtb' \
  -H 'accept: */*' \
  -H 'content-type: application/json' \
  --data-raw '{"query":"\nquery {\n appConfig {\n all_category_cms_page_id\n app_content\n {\n id\n value\n } } }"}'


graphql 要留意输入的类型，输出的类型
在哪个位置检测输入类型
在哪个位置执行 resolve
在哪个位置检测输出类型

如何在原有的接口中 增加 修改 或 删除 字段？
直接修改 schema.graphqls 文件就可以了， magento 会把全部 schema.graphqls 合并，类似于合并 xml 文件一样
https://devdocs.magento.com/guides/v2.3/graphql/develop/extend-existing-schema.html

可以使用这样的方式登录获取 graphql 的 token ，要注意修改帐号密码
curl 'https://magento2.localhost.com/graphql' \
  -H 'accept: */*' \
  -H 'content-type: application/json' \
  -H 'Sec-Fetch-Site: cross-site' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Accept-Language: zh-CN,zh;q=0.9,en;q=0.8,en-GB;q=0.7,en-US;q=0.6' \
  --cookie "XDEBUG_SESSION=vscode" \
  --data-raw $'{"operationName":"Login","variables":{"email":"test.test.test@test.com","password":"passw!1234"},"query":"mutation Login($email: String\u0021, $password: String\u0021) {\\n  generateCustomerToken(email: $email, password: $password) {\\n    token\\n    __typename\\n  }\\n}\\n"}' \
  --compressed -k --no-progress-meter


可以用这句curl验证生成的token
curl 'https://magento2.localhost.com/graphql?query=%20%20%20%20%20%20%20%20query%20\{%20%20%20%20%20%20%20%20%20%20customer%20\{%20%20%20%20%20%20%20%20%20%20%20%20email%20%20%20%20%20%20%20%20%20%20%20%20firstname%20%20%20%20%20%20%20%20%20%20%20%20lastname%20%20%20%20%20%20%20%20%20%20\}%20%20%20%20%20%20%20%20\}%20%20%20%20%20%20%20%20' \
  -H 'authorization: Bearer 10ed30a93cdc11ee9d3b0e4ba1986f92' \
  -H 'accept: */*' \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  --cookie "XDEBUG_SESSION=vscode" \
  --compressed -k --no-progress-meter

可以用 json_pp 来格式化 curl 的输出，前提是 curl 里的输出是 json 字符串
像这样
curl 'https://magento2.localhost.com/graphql?query=%20%20%20%20%20%20%20%20query%20\{%20%20%20%20%20%20%20%20%20%20customer%20\{%20%20%20%20%20%20%20%20%20%20%20%20email%20%20%20%20%20%20%20%20%20%20%20%20firstname%20%20%20%20%20%20%20%20%20%20%20%20lastname%20%20%20%20%20%20%20%20%20%20\}%20%20%20%20%20%20%20%20\}%20%20%20%20%20%20%20%20' \
  -H 'authorization: Bearer 10ed30a93cdc11ee9d3b0e4ba1986f92' \
  -H 'accept: */*' \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  --cookie "XDEBUG_SESSION=vscode" \
  --compressed -k --no-progress-meter | json_pp

如果在网页端已经登录的前提下，可以在网页的 console 里用这样的代码发送 graphql 请求


graphqlquery=$(cat <<- EOF
query {
  customer {
    email
    firstname
    lastname
  }
}
EOF
);
graphqlquery=$(echo -n $graphqlquery | php -r 'print(http_build_query(["query"=>file_get_contents("php://stdin")]));');
curl -v -L -k 'https://magento2.localhost.com/graphql?'$graphqlquery \
    -H 'authorization: Bearer 214dee33a45a11eeae4800e04c947949' \
    -H 'accept: */*' \
    -H 'cache-control: no-cache' \
    -H 'accept: application/json' \
    --cookie "XDEBUG_SESSION=vscode" \
    --resolve magento2.localhost.com:80:127.0.0.1 \
    --resolve magento2.localhost.com:443:127.0.0.1 \
    --no-progress-meter

拦截这个方法就能拿到 graphql 的输入和输出
Magento\Framework\GraphQl\Query\ResolverInterface resolve

-->

浏览器可以安装这个拓展 https://github.com/altair-graphql/altair

这是 graphql 的中文文档 https://graphql.cn/

参考 https://devdocs.magento.com/guides/v2.4/graphql/index.html

## 新建索引器

### magento 索引的运行原理

magento 的索引器有两种类型
- update on save
    - 原始数据更新时会直接调用 indexer 的对象，更新缓存
- update by schedule
    - 原始数据更新会通过触发器更新 view_id_cl 表，然后再通过定时任务来更新缓存
    - view_id_cl 表和触发器都是 magento 自动生成的
        - 触发器会根据表名成三个，只要表有更新，触发器就会运行
            - trg_表名_after_insert
            - trg_表名_after_update
            - trg_表名_after_delete
        - 触发器运行时会更新 view_id_cl 表
        - 这些触发器里可能会关联多个索引器，也就是说 indexer 的触发器是共用的
    - view_id_cl 的表的 view_id 就是 mview.xml 中的 id
    - view_id_cl 这类表只有两个字段 version_id 和 entity_id
    - version_id 是自动递增的
        - 只要和 mview_state 的 version_id 不一致，就会被认为时有索引需要更新

两个和索引器相关的表
- indexer_state
    - state_id
    - indexer_id
    - status
        - valid 有效的
        - invalid 无效的，原数据有修改，索引应该更新
        - working 工作中
    - updated
    - hash_config
- mview_state
    - state_id
    - view_id
    - mode
        - enabled 启用，表示这个索引器的类型是 update on schedule
        - disabled 禁用，表示这个索引器的类型是 update on save
    - status
        - idle 空闲的
        - suspended 暂停
        - working 工作中
    - updated
    - version_id


<!--

    还要留意这两个方法 
    vendor\magento\framework\Model\AbstractModel.php
        afterSave
        afterCommitCallback

    indexer 的 callblack 是在模型的 save 方法执行时加上去的
    然后在 save 方法中会执行 commit 方法
    然后就是在 afterCommit 中执行 callback
    vendor\magento\framework\Model\ResourceModel\AbstractResource.php commit 这个方法里本身也会调用回调函数，但似乎没有什么作用
        vendor\magento\framework\Model\ExecuteCommitCallbacks.php afterCommit
            然后就是 indexer 的 reindex 方法
            callback 的方法不单有 indexer

        callblack 用类似这样的代码来执行 indexer
        /** @var \Magento\Framework\Indexer\IndexerRegistry */
        $this->indexerRegistry->get($indexer_id)->reindexRow($model->getId());
            vendor\magento\module-indexer\Model\Indexer.php reindexRow
                具体的 indexer 的 executeRow 方法


    几个关键的对象都是显式调用的。。。
    vendor\magento\module-catalog\Model\Product.php afterSave
    $this->_getResource()->addCommitCallback([$this, 'reindex']);

    但我还没找到通用的方法。。。
    又或者有没有一种可能，只有那关键的几个对象能用索引器。。。

vendor\magento\framework\Model\ExecuteCommitCallbacks.php afterCommit 这个是拦截器
    vendor\magento\framework\Model\AbstractModel.php afterCommitCallback 这个是回调函数

好像和这两个包有关，但这两个包不是来自magento官方
amasty/mostviewed
amasty/ogrid


vendor\magento\framework\EntityManager\Observer\AfterEntitySave.php
afterCommitCallback

我自己写的 indexer 好像也没有在 on save 时更新
实际上整个项目只有三个自定义的索引器，其中两个还是我写的，而且也写得不好。

第一个不是我写的自定义索引器也没有生效

会不会是因为 indexer.xml 里没有设置 saveHandler ，虽然文档里没有明确说明要设置这个
但 catalog_product_attribute 也没有设置 saveHandler ，同样也有效果

会不会是因为我从命令行运行所以没执行到索引？
好像也不是，我从web运行一次也同样没有效果

magento2 的 on save 索引似乎确实无法开箱即用，始终要写几行代码，类似这样，加在模型类里的 afterSave 方法里
        /** @var \Magento\Framework\Indexer\IndexerRegistry */
        $indexer = $this->indexerRegistry->get(static::INDEXER_ID);
        if (!$indexer->isScheduled()) {
            $indexer->reindexRow($model->getId());
        }
https://github.com/magento/devdocs/issues/1596
https://github.com/magento/magento2/issues/8866


手动更新
    admin
    命令行
自动更新
    on save
    update by schedule

magento2 的 indexer 看上去更像是数据库中的物化视图，只是mysql不支持物化视图（Materialized view）

-->

### 新建索引的步骤

0. 在模块目录 etc 新建 inderx.xml
    ```xml
    <?xml version="1.0"?>
    <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Indexer/etc/indexer.xsd">
        <indexer id="test_indexer" 
            view_id="test_indexer"
            class="Vendor\Extension\Model\Indexer\Test"
            >
            <title translate="true">test_indexer</title>
            <description translate="true">Test Indexer</description>
        </indexer>
    </config>
    ```

0. 在模块目录 etc 新建 mview.xml
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="urn:magento:framework:Mview/etc/mview.xsd">
        <view id="test_indexer"
            class="Vendor\Extension\Model\Indexer\Test"
            group="indexer" >
            <subscriptions>
                <table name="sales_order" entity_column="entity_id"/>
            </subscriptions>
        </view>
    </config>
    ```
    - view 节点的 id 对应 indexer.xml 里 indexer 节点的 view_id
    - view 节点的 class 和 indexer.xml 里 indexer 节点的 class 是一致的
    - subscriptions 是传递给 indexer class 的参数，是某一个表的某一列，可以是多个表
    - mview 是 materialized view 的缩写

0. 在模块目录 model/indexer 新建 TestIndexer.php
    ```php
    <?php
    namespace Vendor\Extension\Model\Indexer;

    class Test implements \Magento\Framework\Indexer\ActionInterface, \Magento\Framework\Mview\ActionInterface
    {
        /**
         * @inheritdoc
         */
        public function executeFull()
        {
            $this->reindex();
        }

        /**
         * @inheritdoc
         */
        public function executeList(array $ids)
        {
            $this->execute($ids);
        }

        /**
         * @inheritdoc
         */
        public function executeRow($id)
        {
            $this->execute([$id]);
        }

        /**
         * @inheritdoc
         */
        public function execute($ids)
        {
            $this->reindex($ids);
        }

        /**
         * @param int[] $ids
         * @return void
         */
        protected function reindex($ids = null)
        {
            if ($ids === null) { // 更新全部索引

            } else { // 根据传入的 id 更新索引

            }
        }
    }
    ```

0. 运行这句命令重建索引
    ```
    php bin/magento indexer:reindex test_indexer
    ```

0. 可以在后台里查看索引的状态
    ```
    后台 -> SYSTEM -> Index Management
    ```

### 相关命令

- 在命令行里重建索引
    ```
    php bin/magento indexer:reindex
    php bin/magento indexer:reindex [indexer]
    ```

- 索引器的信息，就是显示 title 和 desc
    ```
    php bin/magento indexer:info
    ```

- 索引器的状态，就是显示 Ready Reindex Processing
    ```
    php bin/magento indexer:status
    php bin/magento indexer:status [indexer]
    ```

- 索引器的模式，就是显示 Update on save 或 Update by schedule
    ```
    php bin/magento indexer:show-mode
    php bin/magento indexer:show-mode [indexer]
    php bin/magento indexer:set-mode {realtime|schedule} [indexer]
    ```

- 使特定或全部索引起失效
    ```
    php bin/magento indexer:reset
    php bin/magento indexer:reset [indexer]
    ```

- 上面的命令提及到的 [indexer] 是 inderx.xml 文件里的 indexer 节点的 id 属性

### 在定时任务中运行的 indexer

多数情况下 indexer 是以定时任务的形式运行的
（虽然也可以使用其它方式运行，但文档里的里的例子就是用定时任务的）
```
* * * * * php bin/magento cron:run --group=index
```

定时任务的配置文件在这个位置
```
vendor\magento\module-indexer\etc\crontab.xml
```

这个 crontab.xml 文件里有三个任务
- indexer_reindex_all_invalid
    - 重建索引，类似于 php bin/magento indexer:reindex 的效果
- indexer_update_all_views
    - 更新索引，根据 view_id_cl 表中的记录，更新索引
- indexer_clean_all_changelogs
    - 删除 view_id_cl 表中过时的记录

因为是定时任务，所以可以用这样的 sql 观察到 indexer 的运行记录
```sql
SELECT * from cron_schedule
WHERE job_code in ('indexer_reindex_all_invalid', 'indexer_update_all_views', 'indexer_clean_all_changelogs')
order by schedule_id desc;
```

也可以往 cron_schedule 插入记录，让定时任务中的 indexer 尽快运行。定时任务有可能会 miss ，所以可以多插入几条记录。
```sql
INSERT INTO cron_schedule (job_code,status,created_at,scheduled_at)
VALUES
('indexer_update_all_views','pending',CURRENT_TIMESTAMP(), date_add(CURRENT_TIMESTAMP(), interval 1 minute)),
('indexer_update_all_views','pending',CURRENT_TIMESTAMP(), date_add(CURRENT_TIMESTAMP(), interval 2 minute)),
('indexer_update_all_views','pending',CURRENT_TIMESTAMP(), date_add(CURRENT_TIMESTAMP(), interval 3 minute)),
('indexer_reindex_all_invalid','pending',CURRENT_TIMESTAMP(), date_add(CURRENT_TIMESTAMP(), interval 5 minute)),
('indexer_clean_all_changelogs','pending',CURRENT_TIMESTAMP(), date_add(CURRENT_TIMESTAMP(), interval 10 minute));
```

可以用这样的 sql 来观察 indexer 的状态。直接运行 sql 语句比运行 命令行会快不少
```sql
select * from indexer_state where indexer_id = 'example_indexer';
select * from mview_state where view_id = 'example_indexer';
select * from view_id_cl; -- view_id 就是 mview.xml 中的 id
```

笔者在本地开发时，会用这样的命令确保定时任务一直在运行，
然后再往 cron_schedule 插入记录，让对应的 indexer 尽快执行。
```bash
php -r "while(true){exec('php bin/magento cron:run --group=index');sleep(3);}"
```

### 参考

https://developer.adobe.com/commerce/php/development/components/indexing/custom-indexer/

http://aqrun.oicnp.com/2019/11/10/12.magento2-indexing-reindex.html

## 新建定时任务

### 新建定时任务的步骤

0. 在模块目录 etc 新建 crontab.xml
    ```xml
    <?xml version="1.0"?>
    <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Cron:etc/crontab.xsd">
        <group id="default">
            <job name="order_complete_fulfillment_end_date_expire" instance="Vendor\Extension\Cron\Order\FulfillmentEndDateExpireCron" method="execute">
                <schedule>0 2 * * *</schedule>
            </job>
        </group>
    </config>
    ```
0. 在模块目录里新建文件夹 cron
0. 在 cron 文件夹里新建一个普通的类，并在这个类里实现一个没有参数的 execute 方法

### 任务组

在模块目录 etc 新建 cron_groups.xml
```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Cron:etc/cron_groups.xsd">
    <group id="token_expired">
        <schedule_generate_every>1</schedule_generate_every>
        <schedule_ahead_for>4</schedule_ahead_for>
        <schedule_lifetime>15</schedule_lifetime>
        <history_cleanup_every>1440</history_cleanup_every>
        <history_success_lifetime>60</history_success_lifetime>
        <history_failure_lifetime>600</history_failure_lifetime>
        <use_separate_process>1</use_separate_process>
    </group>
</config>
```

| 配置 | 值 | 含义 |
|------|----|------|
| group id="token_expired" | token_expired | Cron 组 ID，必须和 crontab.xml 里 `<group id="token_expired">` 对应 |
| schedule_generate_every | 1 | 每 1 分钟生成一次该组的任务调度 |
| schedule_ahead_for | 4 | 提前 4 分钟生成未来要执行的任务 |
| schedule_lifetime | 15 | 任务生成后，如果计划执行时间过后 15 分钟内仍未被执行，会被标记为 missed |
| history_cleanup_every | 1440 | 每 1440 分钟，也就是每 24 小时清理一次 Cron 历史记录 |
| history_success_lifetime | 60 | 成功的 Cron 执行记录保留 60 分钟，即 1 小时 |
| history_failure_lifetime | 600 | 失败的 Cron 执行记录保留 600 分钟，即 10 小时 |
| use_separate_process | 1 | 该 Cron 组使用独立 PHP 进程运行，和默认 default 组隔离 |


group 节点的 id 对应 crontab.xml 里 config group 的 id

在后台的这个位置可以查看任务组
```
Stores > Settings > Configuration > ADVANCED > System -> Cron (Scheduled Tasks)
```

### 运行定时任务

修改过 cron 和 cron_groups 需要重新编译并清空缓存才会生效
```
php bin/magento setup:di:compile
php bin/magento cache:clean
```

运行全部任务组
```
php bin/magento cron:run
```

运行 default 任务组，一般的定时任务都在 default
```
php bin/magento cron:run --group=default
```

运行 index 任务组，这是索引器的任务组，就是 by schedule 类型的索引器
```
php bin/magento cron:run --group=index
```

运行其他任务组修改 --group 参数就可以了

然后让 cron:run 一直运行就可以的了，官方文档提供了使用 crontab 的例子，默认情况下队列好像也是用 crontab 运行。
```
* * * * * php bin/magento cron:run
```

magneto 还提供了自动生成 crontab 配置的命令
```
php bin/magento cron:install # 加上 magento 的 cron ，不影响其他配置
php bin/magento cron:install --force # 加上 magento 的 cron ，清除其他配置
php bin/magento cron:remove # 移除 magento 的 cron
```

运行了 cron:install 后，可以用 crontab -l 来查看
```
crontab -l
#~ MAGENTO START c5f9e5ed71cceaabc4d4fd9b3e827a2b
* * * * * /usr/bin/php /var/www/html/magento2/bin/magento cron:run 2>&1 | grep -v "Ran jobs by schedule" >> /var/www/html/magento2/var/log/magento.cron.log
#~ MAGENTO END c5f9e5ed71cceaabc4d4fd9b3e827a2b
```

不同的 group 可以使用不同的 cron 表达式
```
* * * * * /usr/bin/php /var/www/html/magento2/bin/magento cron:run --group=default 2>&1 | grep -v "Ran jobs by schedule" >> /var/www/html/magento2/var/log/magento.cron.log
*/10 * * * * /usr/bin/php /var/www/html/magento2/bin/magento cron:run --group=index 2>&1 | grep -v "Ran jobs by schedule" >> /var/www/html/magento2/var/log/magento.cron.log
```

这是 crontab 配置的解释
- 2>&1 是把标准错误重定向到标准输出
- grep -v "Ran jobs by schedule" 是忽略执行成功的日志
- /var/www/html/var/log/magento.cron.log 是 cron 的日志文件

自己写 crontab 配置或用其它方式（例如 supervisor ）让 cron:run 一直运行也是可以的了

<!-- 
模块名 magento/module-cron
模型文件 vendor\magento\module-cron\Model\Schedule.php
定时任务可能的状态
pending 计划中
running 运行中
success 运行成功
missed 错过
error 运行失败

插入的语句如果执行的时间太迟，可能会被删掉？
在这个位置，会把schedule_at不符合cron表达式的记录删掉，再执行符合cron表达式的任务
vendor\magento\module-cron\Observer\ProcessCronQueueObserver.php
    _generateJobs
        saveSchedule
    cleanupScheduleMismatches
        schedule->trySchedule
之前没发现这个问题，是因为我是用 index 去测试的，index的cron表达式全是 * 或 每十分钟 执行一次，很容易遇到正确的时间，所以就没有发现这个问题
所以，强行向数据库插记录，也不是总是能成功执行到对应的定时任务

输入 magento cron:run 命令两三次。
第一次输入命令时，它会将作业排入队列；随后，将运行cron作业。 必须输入命令 至少 两次。

cron 命令的这个参数应该是用来标识 父进程 和 子进程 的
bootstrap=

vendor\magento\module-cron\Console\Command\CronCommand.php
vendor\magento\framework\App\Cron.php
vendor\magento\module-cron\Observer\ProcessCronQueueObserver.php
父进程为一个组开启一个进程
子进程中
    先设置一个锁
    获得锁后
        清除过期的任务
            删除 cron_schedule 表的记录
        新建任务
            在 cron_schedule 表中插入新记录
    执行任务
        根据 cron_schedule 表中的记录执行任务



在数据库里修改 cron 的 cron expr
path
crontab/group_id/jobs/job_id/schedule/cron_expr
这一段其实是自定义的
这一段需要现在 crontab.xml 里配置
通常这一段会覆盖 xml 文件中 schedule 的值
这个修改好像生效了。。。
crontab/reports/jobs/promotion_group_attribute/schedule/cron_expr
这个可能是要重新部署才能生效，即使是改数据库，可能是一次缓存了

输出全部的 cronjob
/** @var \Magento\Cron\Model\Config\Data */
$configData = $objectManager->get(\Magento\Cron\Model\Config\Data::class);
var_dump($configData->getJobs());

php -a <<- 'EOF' > cron.json
try {
require __DIR__ . '/app/bootstrap.php';
$bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
$objectManager = $bootstrap->getObjectManager();
$areaCode = \Magento\Framework\App\Area::AREA_CRONTAB;
$objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
$objectManager->configure(
    $objectManager
        ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
        ->load($areaCode)
);
/** @var \Magento\Cron\Model\Config\Data */
$configData = $objectManager->get(\Magento\Cron\Model\Config\Data::class);
echo json_encode($configData->getJobs(), JSON_PRETTY_PRINT);
} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
EOF

SELECT * from cron_schedule order by schedule_id desc limit 10;
SELECT * from cron_schedule WHERE job_code in ('promotion_group_attribute') order by schedule_id desc;
INSERT INTO cron_schedule (job_code,status,created_at,scheduled_at) VALUES ('promotion_group_attribute','pending',CURRENT_TIMESTAMP(), date_add(CURRENT_TIMESTAMP(), interval 1 minute));
INSERT INTO cron_schedule (job_code,status,created_at,scheduled_at) VALUES ('promotion_group_attribute','pending',CURRENT_TIMESTAMP(), CURRENT_TIMESTAMP());


UPDATE cron_schedule
	SET
        scheduled_at=DATE_FORMAT('2023-05-18T16:51:00+08:00', "%Y-%m-%d %H:%i")
	WHERE schedule_id=54999675;


DELETE FROM cron_schedule
	WHERE schedule_id=55149474;



INSERT INTO core_config_data (`scope`, scope_id, `path`, value, updated_at) VALUES ('default', 0, 'crontab/reports/jobs/promotion_group_attribute/schedule/cron_expr', '0 13,17 * * *', CURRENT_TIMESTAMP());

SELECT x.* FROM core_config_data x
WHERE `path` LIKE 'crontab%'
ORDER BY x.config_id DESC

DELETE FROM core_config_data
	WHERE config_id=2578;


直接在命令行里运行 cronjob ，要在项目的根目录里运行，数据库里就没有运行记录了
php -a <<- 'EOF'
try {
require __DIR__ . '/app/bootstrap.php';
$bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
$objectManager = $bootstrap->getObjectManager();
$areaCode = \Magento\Framework\App\Area::AREA_CRONTAB;
$objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
$objectManager->configure(
    $objectManager
        ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
        ->load($areaCode)
);
$objectManager->get(\Magento\Framework\App\AreaList::class)->getArea($areaCode)->load(\Magento\Framework\App\Area::PART_TRANSLATE);

$instance = \Magento\Sales\Cron\CleanExpiredQuotes::class;
$method = 'execute';
$cronJob = $objectManager->get($instance);
call_user_func([$cronJob, $method]);
} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
EOF

直接在命令行里运行 cronjob ，要在项目的根目录里运行，正确地填写 groupId 和 jobCode ，数据库里也有运行记录了
php -a <<- 'EOF'
try {
require __DIR__ . '/app/bootstrap.php';
$bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
$objectManager = $bootstrap->getObjectManager();
$areaCode = \Magento\Framework\App\Area::AREA_CRONTAB;
$objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
$objectManager->configure(
    $objectManager
        ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
        ->load($areaCode)
);
$objectManager->get(\Magento\Framework\App\AreaList::class)->getArea($areaCode)->load(\Magento\Framework\App\Area::PART_TRANSLATE);


$groupId = 'default';
$jobCode = 'order_complete_fulfillment_end_date_expire';
$currentTime = time();

$processCronQueueObserver = $objectManager->get(\Magento\Cron\Observer\ProcessCronQueueObserver::class);
$reflection = new \ReflectionClass($processCronQueueObserver);

$property = $reflection->getProperty('_config');
$cronConfig = $property->getValue($processCronQueueObserver);
$jobGroupsRoot = $cronConfig->getJobs();
$jobConfig = $jobGroupsRoot[$groupId][$jobCode];

$schedule = $reflection->getMethod('createSchedule')->invokeArgs($processCronQueueObserver, [
    $jobCode, $jobConfig['schedule'], $currentTime
]);

$method = $reflection->getMethod('_runJob');
$method->invokeArgs($processCronQueueObserver, [
    $currentTime + 1,
    $currentTime,
    $jobConfig,
    $schedule,
    $groupId
]);

$schedule->save();

} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
EOF


-->

## 队列

<!--

列出所有消费者
php bin/magento queue:consumers:list

启用名为 sales_rule.codegenerator 的消费者
php bin/magento queue:consumers:start sales_rule.codegenerator

好像每个消费者都需要一个单独的命令
当一个队列中的消息都处理完后，这个命令就会停止，如果需要处理新的消息需要手动重新启动或通过定时任务启动

php bin/magento queue:consumers:start [--max-messages=<value>] [--batch-size=<value>] [--single-thread] [--area-code=<value>] <consumer_name>

https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/message-queues/manage-message-queues.html

无法查看定时任务的组？

--max-messages=<number>： 指定当前进程最多处理多少条消息后自动退出。
    默认值为 0（不限制数量，常驻运行）。
    在生产环境中，强烈建议设置一个上限（如 --max-messages=1000），配合进程守护工具重启，以防止 PHP 长期运行导致内存泄漏。
--batch-size=<number>： 每次从队列中批量拉取多少条消息进行处理（取决于具体消费者是否支持批量消费）。
--single-thread： 强制以单线程模式运行（防止同一台服务器上意外启动多个相同的消费者进程）。
--area-code=<area>： 指定运行时的区域代码（如 adminhtml、frontend、crontab），某些依赖特定区域配置或模板的任务需要指定此项。


“达到上限自动退出 + 守护进程自动重启”的组合，是 PHP 生态处理长驻队列防止内存泄漏的标准最佳实践。


app/etc/env.php 中，关于队列的配置
    'queue' => [ // 连接驱动与消费者行为
        // 1. 指定默认驱动（db | amqp | stomp）
        'default_connection' => 'amqp',

        // 2. RabbitMQ 连接信息
        'amqp' => [
            'host' => '127.0.0.1',
            'port' => '5672',
            'user' => 'magento',
            'password' => 'your_password',
            'virtualhost' => '/',
            'ssl' => false, // 如需 TLS 加密可传入 SSL 选项数组
        ],

        // 3. 队列为空时是否持续挂起等待（1=持续等待，0=无消息立即退出）
        'consumers_wait_for_messages' => 1,

        // 4. 仅当队列中有待处理消息时才允许 Cron 创建消费者进程（1=开启，0=关闭）
        'only_spawn_when_message_available' => 1,
    ],

    'cron_consumers_runner' => [ // Cron 自动调度策略
        'cron_run' => true,
        'max_messages' => 10000,
        'consumers' => [
            'exportProcessor',
        ],
        'multiple_processes' => [
            // 'async.operations.all' => 2, // 仅在使用 AMQP/STOMP 时推荐开启
        ],
    ],


可以一部分队列用 cron
一部分队列用 守护进程启动（例如 Supervisor systemd ）
    Supervisor 或 systemd 的配置文件要怎么写？

cron 是如何启动队列的
    cron 通过 php bin/magento cron:run 或 php bin/magento cron:run --group=consumers 触发 consumers_runner 任务
    consumers_runner 判断 app/etc/env.php 中的 配置
    拉起队列消费者（queue:consumers:start）进程
        /usr/bin/php /var/www/magento2/bin/magento queue:consumers:start <consumer_name> --max-messages=10000 --single-thread >/dev/null 2>&1 &
        如果 multiple_processes 有设置，则可以拉起多个 消费者进程
        consumers_runner是通过 pid 判断 同一个消费者有多少个进程在同时运行（所以，windows 用不了这个配置）
            如果发现当前只有 1 个进程在跑（另外 2 个处理完 --max-messages 退出了），Cron 就会精准补齐差额，只新拉起 2 个进程，确保总进程数始终维持在 3 个。
    拉起队列消费者进程后，定时任务就结束了，队列消费者进程不会阻塞定时任务



使用 Windows 任务计划程序 + 互斥锁（无第三方软件方案）
如果服务器不允许安装第三方工具，可以使用 Windows 自带的任务计划程序（Task Scheduler），利用其内置的“防止多实例运行”功能替代 PID 检测：
1. 创建任务： 打开“任务计划程序” -> 点击“创建任务”。
2. 设置触发器： 设为“按预定计划”，每 1 分钟重复一次（无限期）。
3. 设置操作： 启动程序 C:\php\php.exe，参数填 bin/magento queue:consumers:start codegeneratorProcessor --max-messages=1000，起始于填写 Magento 根目录。
4. 开启防重复锁（核心）： 切换到 “设置” 选项卡，在底部找到 “如果任务已经在运行，则以下规则适用”，选择 请勿启动新实例（Do not start a new instance）。
    原理： Windows 任务计划程序会在内核层面追踪它自己拉起的进程句柄，只要上一个 php.exe 还没退出，下一分钟触发时就会直接跳过，完美替代了 Linux 下的 PID 文件检测。




consumers
消费者


vendor\magento\module-message-queue\etc\crontab.xml
vendor\magento\module-message-queue\etc\cron_groups.xml
Magento\MessageQueue\Model\Cron\ConsumersRunner
vendor/magento/module-message-queue/Model/Cron/ConsumersRunner.php
vendor/magento/module-message-queue/etc/di.xml
vendor/magento/module-cron/etc/di.xml
    vendor/magento/framework/Shell.php
        Magento\Framework\ShellInterface -> Magento\Framework\Shell 这个是默认映射规则？
    vendor/magento/framework/Shell/CommandRendererBackground.php
        Magento\Framework\Shell\CommandRendererInterface -> Magento\Framework\Shell\CommandRendererBackground


这是通过 cron 来运行 队列
php bin/magento cron:run --group=consumers
这种通过 cron 运行的队列会启用所有消费者？

php -r "while(true){exec('php bin/magento cron:run --group=default');sleep(1);}"
php -r "while(true){exec('php bin/magento cron:run --group=index');sleep(10);}"
php -r "while(true){exec('php bin/magento cron:run --group=consumers');sleep(5);}"


这种写法是有效果的
nohup sh -c 'while true; do php bin/magento queue:consumers:start codegeneratorProcessor --max-messages=1000 >> var/log/consumer_codegenerator.log 2>&1; sleep 2; done' >/dev/null 2>&1 &

这种写法的缺点
    1 外层 sh 进程无保活机制： 这条命令的本质是一个在后台运行的 Shell 死循环。如果因为操作系统内存吃紧（触发 Linux OOM Killer 杀进程）、宿主机重启，或者有人误操作 kill 掉了这个 sh 进程，整个死循环就会彻底终止，没有任何机制能把它重新拉起来。
    2 用 kill 外层 sh ，可能会导致 queue:consumers:start 进程编程 孤儿进程
    3  缺乏“优雅停机（Graceful Shutdown）”机制
    4 日志文件无限膨胀，没有自动切割（Log Rotation）
    5 故障死循环与资源耗尽（无熔断退避）
        对比 Supervisor： Supervisor 具备 startretries（最大重试次数）和失败状态熔断（FATAL），连续启动失败后会自动停止重试，保护系统资源。
    6 无法防止重复启动（无并发锁）
        手抖多开风险： 如果你忘记了后台是否已经跑了这条命令，或者另一个运维同事不知道你已经启动过，再次执行一遍完全相同的命令，
        系统会毫无阻拦地启动第二套 while true 循环。
    7 可观测性极差（运维盲盒）
        很难观察到 队列的状态 和 运行时间
所以最好还是用 cron 或 守护进程 来运行队列


ps -elf

查看 ppid 是 3138 的记录
ps -elf | awk '$3 == 3138



MySQL适配器将消息存储在数据库中。 三个数据库表（queue、queue_message和queue_message_status）管理消息队列工作负载
queue
    id
    name 来自 queue_consumer.xml 的 consumer -> queue
queue_message
    id
    topic_name 来自 communication.xml 的 topic -> name
    body
queue_message_status
    id
    queue_id -> queue 的 id
    message_id -> queue_message 的 id
    updated_at
    status
    number_of_trials

SELECT * FROM queue WHERE name = 'product_alert.queue' limit 1
SELECT * FROM queue_message x WHERE topic_name = 'product_alert' limit 10
SELECT * FROM queue_message_status WHERE queue_id = (
    SELECT id FROM queue WHERE name = 'product_alert.queue' limit 1
) limit 10;
SELECT * FROM queue_message_status WHERE message_id = (
    SELECT id FROM queue_message WHERE topic_name = 'product_alert' limit 1
) limit 10;

status 的值在这个文件里
vendor/magento/module-mysql-mq/Model/QueueManagement.php


magento2 默认只支持 MySQL 或 RabbitMQ 作为 队列
新版似乎也支持 ActiveMQ Artemis 了
虽然也可以通过扩展实现 redis 队列

queue.xml 主要用于定义消息队列的属性和配置。
从 Magento 2.2 开始，该文件已被官方弃用（deprecated）
https://developer.adobe.com/commerce/php/development/components/message-queues/migration/


在 Magento 2.3 及更高版本（尤其是 2.4+）中，消息队列的配置主要通过以下文件完成：
queue_consumer.xml 主要用于定义如何消费和处理这些消息。

communication.xml 定义消息主题（Topic） 和消息接口
queue_consumer.xml 定义消费者及其配置（如连接方式、处理类、并行数量等）
queue_publisher.xml 将主题映射到发布者（连接/交换机）
queue_topology.xml 定义交换器（Exchange）、队列（Queue） 以及它们之间的绑定关系（Binding）

-->

## 新建一个插件 Plugins (Interceptors)

1. 新建 Plugins 类
    - 通常在模块里的 Plugins 文件下新建
    - 拦截器就是一个普通的类
    - 拦截器的方法就是被拦截的方法前面加上 before around after 这三个关键词
        - 拦截器的方法名始终以小驼峰命名
    - 在原本的类里，只有 public 方法才可以被拦截
1. 修改模块的 etc 文件夹下的 di.xml
    - 例子
        ```xml
        <config>
            <type name="需要拦截的类名（要填完整的类名）">
                <plugin name="拦截器名称" type="拦截器的类名（要填完整的类名）" sortOrder="排序" disabled="false" />
            </type>
        </config>
        ```
    - 如果要禁用拦截器 disabled 填 true 就可以了
    - sortOrder 和 disabled 都不是必填的
    - sortOrder 是升序排序
    - sortOrder 未指定时会按加载顺序排序，先加载的在前面执行
1. 运行 php bin/magento setup:di:compile 或 php bin/magento setup:upgrade
    1. 拦截器必须通过编译才能生效
    1. 编译后的拦截器会在 generate 文件夹里生成一个对应的 Interceptor 类
    1. 在开发者模式时可以不通过编译，拦截器在运行时生成
    1. 生成的 Interceptor 类，通过 use 的方式继承 \Magento\Framework\Interception\Interceptor
    1. \Magento\Framework\Interception\Interceptor 的 ___callPlugins 方法是拦截器实现的核心
1. 拦截器的运行顺序
    1. before -> around -> after
    1. 会先统一执行完一类拦截器再执行下一类拦截器
    1. 拦截器的顺序，就是配置文件里的那个 sortOrder 参数是用在同类拦截器的排序的
1. 三种方法的入参和出参
    - before
        - 入参
            - 原本的对象 $subject
            - 原本的入参（这是一个可变长参数 ...array_values($arguments)）
        - 出参
            - null 或 一个数组
            - 如果是 null 那么 原本的入参不会变
            - 如果是一个数组，那么数组会替代原本的入参
    - around
        - 入参
            - 原本的对象 $subject
            - 匿名函数proceed(拦截器运行的匿名方法)
                - proceed 在拦截器的around方法里运行
            - 原本的入参（这是一个可变长参数 ...array_values($arguments)）
        - 出参
            - 和执行结果类型一样的$result
    - after
        - 入参
            - 原本的对象 $subject
            - 执行的结果 $result
            - 原本的入参（这是一个可变长参数 ...array_values($arguments)）
        - 出参
            - 和执行结果类型一样的 $result

1. 参考 https://developer.adobe.com/commerce/php/development/components/plugins/

<!--

Interceptors 类具体的位置
generated/code/{Class}/Interceptor.php

generated/metadata
global.php
    声明构造函数 和 preferences
    第一个大的数组是 声明构造函数
    第一个大的数组是 preferences
    可以看作是 di.xml 的缓存

primary-global-plugin-list.php
声明 plugin

interception.php
用于判断一个类有没有插件

-->


## 替换其它模块里的类 (preference)

<!--

di.xml

<preference for="Magento\Banner\Model\Banner\Validator" type="LocalDev\HomeBanner\Model\Banner\Validator" />

<preference for=“原始类或接口” type=“新的类” />

preference 的优点是可以方便地修改或扩展已有的类或接口
preference 的缺点是可能会导致类之间的冲突，因为一次只能有一个 preference 生效，除非你手动地让它们链式地继承

声明接口的实现
声明类的参数
虚拟类
替换类

-->

## 事件和观察者 (Events and Observers)

1. 在配置文件里声明一个事件
    - 在模块的 etc 文件夹下的 events.xml ，加上类似于这样的一段
        ```xml
        <?xml version="1.0"?>
        <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Event/etc/events.xsd">
            <event name="customer_save_after_data_object">
                <observer name="upgrade_order_customer_email" instance="Magento\Customer\Observer\UpgradeOrderCustomerEmailObserver"/>
                <observer name="upgrade_quote_customer_email" instance="Magento\Customer\Observer\UpgradeQuoteCustomerEmailObserver"/>
            </event>
        </config>
        ```
1. 新建一个观察者类
    - 新建的观察者类的完整类名需要和配置文件里的对应
    - 需要实现这个接口 `Magento\Framework\Event\ObserverInterface`
1. 在需要的位置触发事件，类似于这样
    ```php
    // 第一个参数是事件名；第二个参数是一个数组，用于传递参数给观察者
    // $this->_eventManager 的类型 \Magento\Framework\Event\ManagerInterface
    $this->_eventManager->dispatch(
        'admin_user_authenticate_after',
        ['username' => $username, 'password' => $password, 'user' => $this, 'result' => $result]
    );
    ```
1. 参考 https://developer.adobe.com/commerce/php/development/components/events-and-observers/

<!--

从这个方法来看，每个前台页面都能触发一个对应的事件
vendor\magento\framework\App\FrontController.php dispatchPreDispatchEvents
两个参数 action对象 和 request对象
据说如果有 varnish 的缓存则不会触发这类事件

-->

### 直接触发事件（event）

```php
try {
    // 引入 magento2 的引导文件
    require __DIR__ . '/app/bootstrap.php';
    // 创建一个应用对象
    $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
    // 获取一个对象管理器
    $objectManager = $bootstrap->getObjectManager();
    
    // 如果出现这种错误 area code is not set ，则加上这两句， area 的值可以根据实际场景修改
    $areaCode = \Magento\Framework\App\Area::AREA_FRONTEND;
    $objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
    $objectManager->configure(
        $objectManager
            ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
            ->load($areaCode)
    );

    $order = '';
    $invoice = '';
    /** @var \Magento\Framework\Event\ManagerInterface */
    $eventManager = $objectManager->get(\Magento\Framework\Event\ManagerInterface::class);
    $eventManager->dispatch(
            'sales_model_service_quote_submit_success',
            ['order' => $order, 'invoice' => $invoice]
        );

} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
```

### 直接运行观察者（observer）

```php
try {
    // 引入 magento2 的引导文件
    require __DIR__ . '/app/bootstrap.php';
    // 创建一个应用对象
    $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
    // 获取一个对象管理器
    $objectManager = $bootstrap->getObjectManager();
    
    // 如果出现这种错误 area code is not set ，则加上这两句， area 的值可以根据实际场景修改
    $areaCode = \Magento\Framework\App\Area::AREA_FRONTEND;
    $objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
    $objectManager->configure(
        $objectManager
            ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
            ->load($areaCode)
    );

    $order = '';
    $invoice = '';
    $data = ['order' => $order, 'invoice' => $invoice];
    $eventName = 'sales_model_service_quote_submit_success';
    $observerConfig = [ // 这里对应的是 events.xml 里 observer 字段的值
        'instance' => 'Magento\CatalogInventory\Observer\ReindexQuoteInventoryObserver',
        'name' => 'inventory',
    ];
    /** @var \Magento\Framework\Event\InvokerInterface */
    $invoker = $objectManager->get(\Magento\Framework\Event\InvokerInterface::class);
    $event = new \Magento\Framework\Event($data);
    $event->setName($eventName);
    $wrapper = new \Magento\Framework\Event\Observer();
    $wrapper->setData(array_merge(['event' => $event], $data));
    $invoker->dispatch($observerConfig, $wrapper);

} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
```

## 新建一个后台视图

1. 新建路由
    - 在 etc 文件夹下新建 adminhtml 文件夹，在 adminhtml 下新建 routes.xml 并写入以下内容
        ```xml
        <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:App/etc/routes.xsd">
            <router id="admin">
                <route id="partnercode" frontName="partnercode">
                    <module name="LocalDev_HelloModule" />
                </route>
            </router>
        </config>
        ```
1. 视图是一个 xml 文件
    - 视图的命名是根据路由来的
    - 例如
        - 视图名是 partnercode_couponquota_index.xml 对应的路由是 partnercode/couponquota/index
        - 路由是 partnercode/couponquota/index 对应的控制器是 partnercode/Controller/Adminhtml/Couponquota/Index.php
    - 视图文件一般放在这几个位置
        - 后台的视图 模块/view/adminhtml/layout/视图名.xml
        - 前台的视图 模块/view/frontend/layout/视图名.xml
        - 通用的视图 模块/view/base/layout/视图名.xml
    - 这是一个视图的例子
        ```xml
        <?xml version="1.0"?>
        <page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
            <body>
                <referenceContainer name="content">
                    <block class="Magento\Backend\Block\Template" name="extension.coupon_quota.grid.container" template="Vendor_Extension::coupon_quota/index.phtml"/>
                </referenceContainer>
            </body>
        </page>
        ```
    - block 节点参数的解释
        - block 要填完整的类名，如果不是自定义的 block ，就填 \Magento\Backend\Block\Template 或 \Magento\Framework\View\Element\Template
        - name 可以随便填，但最好全局唯一
        - template 填模板的路径，是 模块名::模板的相对路径，可以参考下面的例子
            - 如果视图的绝对路径是 app\code\Vendor\Extension\view\adminhtml\layout\partnercode_couponquota_index.xml
            - 如果模板的绝对路径是 app\code\Vendor\Extension\view\adminhtml\templates\coupon_quota\index.phtml
            - 那么在 template 里的值就填 Vendor_Extension::coupon_quota/index.phtml
1. 视图由 block 组成
    - blcok 是 php 对象
    - 自定义的 block 一般放在 模块/block 这个文件夹里
        - 后台的 block 就要继承这个类 \Magento\Backend\Block\Template
        - 前台的 block 就要继承这个类 \Magento\Framework\View\Element\Template
1. 每个 block 会有一个模板对应，也就是 phtml 后缀的文件。
    - 这是一个模板的例子
        ```php
        <?php
        /** @var \Magento\Framework\View\Element\Template $block */
        ?>
        <p><?=$block->getBaseUrl()?></p>
        ```

## 在后台视图里新建一个表格

<!--

后台的表格是 ui组件 中的 list
magento2 中有两个基础 ui组件
    list
    form


假设已经新建好视图

控制器
创建一个布局文件来加载 UI 组件
    Vendor/Module/view/adminhtml/layout/vendor_module_yourmodel_index.xml
ui_component 的 xml 文件
    Vendor/Module/view/adminhtml/ui_component/vendor_module_yourmodel_listing.xml
数据提供器 ListingDataProvider.php
    Vendor/Module/Ui/DataProvider/YourModel/ListingDataProvider.php
di.xml
    DataProvider
    Magento\Framework\View\Element\UiComponent\DataProvider\CollectionFactory
        Collection

模块 composer.json registration.php module.xml di.xml 
路由 控制器 菜单 权限
模型 资源模型 集合
布局 ui组件 DataProvider


-->

### 新建必要的文件

```
app/code/Vendor/Module/
├── Controller/
│   └── Adminhtml/
│       └── Customer/
│           └── Index.php
├── Model/
│   ├── Customer.php
│   └── ResourceModel/
│       ├── Customer.php
│       └── Customer/
│           └── Collection.php
├── Ui/
│   └── Component/
│       └── DataProvider.php
├── etc/
│   ├── adminhtml/
│   │   ├── acl.xml
│   │   ├── menu.xml
│   │   └── routes.xml
│   ├── di.xml
│   └── module.xml
├── view/
│   └── adminhtml/
│       ├── layout/
│       │   └── vendor_module_customer_index.xml
│       └── ui_component/
│           └── vendor_module_customer_listing.xml
└── registration.php
```

```
app/code/Vendor/Module/
├── Controller/
│   └── Adminhtml/
│       └── Page/
│           └── Index.php
├── etc/
│   ├── adminhtml/
│   │   └── menu.xml
│   └── di.xml
├── view/
│   └── adminhtml/
│       ├── layout/
│       │   └── vendor_module_page_index.xml
│       └── ui_component/
│           └── vendor_module_page_listing.xml
```

Vendor/Module/Controller/Adminhtml/Page/Index.php
```php
<?php

namespace Vendor\Module\Controller\Adminhtml\Page;

use Magento\Backend\App\Action;
use Magento\Backend\App\Action\Context;
use Magento\Framework\View\Result\PageFactory;

class Index extends Action
{
    protected $resultPageFactory;

    public function __construct(Context $context, PageFactory $resultPageFactory)
    {
        parent::__construct($context);
        $this->resultPageFactory = $resultPageFactory;
    }

    public function execute()
    {
        $resultPage = $this->resultPageFactory->create();
        $resultPage->setActiveMenu('Vendor_Module::page_list');
        $resultPage->getConfig()->getTitle()->prepend(__('page List'));

        return $resultPage;
    }

    // protected function _isAllowed()
    // {
    //     return $this->_authorization->isAllowed('Vendor_Module::menu');
    // }
}
```

Vendor/Module/etc/adminhtml/menu.xml
```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Backend:etc/menu.xsd">
    <menu>
        <add id="Vendor_Module::page_list" title="page Grid" module="Vendor_Module" parent="Magento_Backend::system_tools" action="vendor_module/page/index" sortOrder="10" resource="Magento_Backend::admin"/>
    </menu>
</config>
```

Vendor/Module/etc/di.xml
```xml
<config>
    ...
    <type name="Magento\Framework\View\Element\UiComponent\DataProvider\CollectionFactory">
        <arguments>
            <argument name="collections" xsi:type="array">
                <item name="vendor_module_page_listing_data_source" xsi:type="string">Magento\Cms\Model\ResourceModel\Page\Grid\Collection</item>
            </argument>
        </arguments>
    </type>
    ...
</config>
```

Vendor/Module/view/adminhtml/layout/vendor_module_page_index.xml
```xml
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <update handle="styles"/>
    <body>
        <referenceContainer name="content">
            <uiComponent name="vendor_module_page_listing"/>
        </referenceContainer>
    </body>
</page>
```

Vendor/Module/view/adminhtml/layout/vendor_module_page_listing.xml
```xml
<?xml version="1.0"?>
<listing xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Ui:etc/ui_configuration.xsd">
    <argument name="data" xsi:type="array">
        <item name="js_config" xsi:type="array">
            <item name="provider" xsi:type="string">vendor_module_page_listing.vendor_module_page_listing_data_source</item>
            <item name="deps" xsi:type="string">vendor_module_page_listing.vendor_module_page_listing_data_source</item>
        </item>
        <item name="spinner" xsi:type="string">vendor_module_page_columns</item>
    </argument>
    
    <dataSource name="vendor_module_page_listing_data_source">
        <argument name="dataProvider" xsi:type="configurableObject">
            <argument name="class" xsi:type="string">Magento\Cms\Ui\Component\DataProvider</argument>
            <argument name="name" xsi:type="string">ccc_qwe_page_listing_data_source</argument>
            <argument name="primaryFieldName" xsi:type="string">page_id</argument>
            <argument name="requestFieldName" xsi:type="string">page_id</argument>
            <argument name="data" xsi:type="array">
                <item name="config" xsi:type="array">
                    <item name="component" xsi:type="string">Magento_Ui/js/grid/provider</item>
                    <item name="update_url" xsi:type="url" path="mui/index/render"/>
                    <item name="storageConfig" xsi:type="array">
                        <item name="indexField" xsi:type="string">page_id</item>
                    </item>
                </item>
            </argument>
        </argument>
        <argument name="data" xsi:type="array">
            <item name="js_config" xsi:type="array">
                <item name="component" xsi:type="string">Magento_Ui/js/grid/provider</item>
            </item>
        </argument>
    </dataSource>

    <columns name="vendor_module_page_columns">
        <column name="page_id">
            <argument name="data" xsi:type="array">
                <item name="config" xsi:type="array">
                    <item name="filter" xsi:type="string">text</item>
                    <item name="label" xsi:type="string" translate="true">page_id</item>
                </item>
            </argument>
        </column>
        
        <column name="title">
            <argument name="data" xsi:type="array">
                <item name="config" xsi:type="array">
                    <item name="filter" xsi:type="string">text</item>
                    <item name="label" xsi:type="string" translate="true">title</item>
                </item>
            </argument>
        </column>
    </columns>
</listing>
```


## 添加后台日志

在模块的 etc 文件夹下的 logging.xml 里加上类似这样的一段

```xml
<group name="order_retrievepayment">
    <label translate="true">Order Retrieve Payment</label>
    <expected_models>
        <expected_model class="Magento\Sales\Model\Order"></expected_model>
    </expected_models>
    <events>
        <event controller_action="adminportal_order_retrievepayment" action_alias="save" />
    </events>
</group>
```

如果是 post 请求，那么需要在 event 节点里再加一个属性 post_dispatch="postDispatchSimpleSave"
```xml
<event controller_action="adminportal_order_retrievepayment" action_alias="save" post_dispatch="postDispatchSimpleSave"/>
```

controller_action 是 模块名_控制器名_方法名
可以在这两个位置加断点，然后再运行一次请求，就知道具体的 controller_action 是什么了
```
vendor\magento\module-logging\Observer\ControllerPostdispatchObserver.php:52
vendor\magento\module-logging\Model\Processor.php:363
```

然后在后台里勾选对应的选项，按着这样的路径寻找
```
Stores
    Settings
        Configuration
            Advanced
                Admin
                    Admin Actions Logging
                        在配置文件里的 label
```

可以在后台里的这个位置查看日志
```
system -> action logs -> report
```

日志会插入到这个表里 magento_logging_event

## 后台 acl

1. 修改在模块的 etc 文件夹下的 acl.xml
    ```xml
    <?xml version="1.0"?>
    <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Acl/etc/acl.xsd">
        <acl>
            <resources>
                <resource id="Magento_Backend::admin">
                    <resource id="Magento_Sales::sales">
                        <resource id="Magento_Sales::sales_operation">
                            <resource id="Magento_Sales::sales_order">
                                <resource id="Vendor_Extension_AdminPortal::cs_portal" title="CS Portal" sortOrder="10" />
                                <resource id="Magento_Sales::create_new_order" title="Create New Order" sortOrder="20" />
                                <resource id="Magento_Sales::view_order" title="View Order" sortOrder="30" />
                                <resource id="Magento_Sales::order_actions" title="Order Actions" sortOrder="40" />
                                <resource id="Magento_Sales::go_to_archive" title="Go To Order Archive" sortOrder="50" />
                            </resource>
                        </resource>
                    </resource>
            </resources>
        </acl>
    </config>
    ```
    - resource 可以嵌套
    - resource id（模块::操作），这个 resource id 要和控制器定义的 ADMIN_RESOURCE 一致
    - 控制器里有一个常量
        ```php
        class Save extends Action
        {
            public const ADMIN_RESOURCE = 'Magento_Customer::save';
        }
        ```
1. 修改完后要清除缓存才能生效 php bin/magento cache:clean
1. 权限的调整在这个位置 System > Permissions > User Roles
1. 参考 https://developer.adobe.com/commerce/php/best-practices/tutorials/create-access-control-list-rule/

## 新建一个后台菜单

1. 在模块目录下的 etc 文件里新建一个文件
    ```
    module/etc/adminhtml/menu.xml
    ```
1. 在 menu.xml 里加入一段
    ```xml
    <?xml version="1.0"?>
    <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Backend:etc/menu.xsd">
        <menu>
            <add id="Silk_Test::job_head" title="Test" module="Silk_Test" sortOrder="100" parent="Magento_Backend::stores" resource="Silk_Test::job_head" />
            <add id="Silk_Test::job" title="Test" module="Silk_Test" sortOrder="20" parent="Silk_Test::job_head" action="test/job" resource="Silk_Test::job" />
        </menu>
    </config>
    ```
1. 一些参数的解释
    - parent 上级的id
    - title 菜单名称
    - id 唯一识别的id
    - action 转跳的 action ，不填这个就是菜单里的一个分类
    - resource 用于 acl 的
    - module 模块名
1. 参考 https://developer.adobe.com/commerce/php/best-practices/tutorials/create-access-control-list-rule/

## 一些自定义配置

写在模块的 etc/config.xml 文件里

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Store:etc/config.xsd">
    <default>
        <general>
            <file>
                <bunch_size>1000</bunch_size>
            </file>
        </general>
    </default>
</config>
```

写在 core_config_data 表里

```sql
INSERT INTO core_config_data (`scope`,scope_id,`path`,value,updated_at) VALUES ('default',0,'general/file/bunch_size','1000', NOW());

UPDATE core_config_data SET `value` = '500' WHERE `path` = 'general/file/bunch_size' and `scope` = 'default' and `scope_id` = 0;
```

上面两种写法效果是一样的，
可以这样获取配置的值
```php
/** @var \Magento\Framework\App\Config\ScopeConfigInterface */
$scopeConfig = \Magento\Framework\App\ObjectManager::getInstance()->get(Magento\Framework\App\Config\ScopeConfigInterface::class);
$scopeConfig->getValue('general/file/bunch_size');
```

用于查询配置的sql
```sql
select * from core_config_data where path like '%general/file/bunch_size%' limit 10
```

<!--
php -a <<- 'EOF'
try {
    require __DIR__ . '/app/bootstrap.php';
    $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
    $objectManager = $bootstrap->getObjectManager();
    $areaCode = \Magento\Framework\App\Area::AREA_CRONTAB;
    $objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
    $objectManager->configure(
        $objectManager
            ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
            ->load($areaCode)
    );
    /** @var \Magento\Framework\App\Config\ScopeConfigInterface */
    $scopeConfig = $objectManager->get(Magento\Framework\App\Config\ScopeConfigInterface::class);
    var_dump($scopeConfig->getValue('general/file/bunch_size'));
} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
EOF
-->

还可以用命令行来修改配置，这种修改会保存在数据库里
https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/cli/configuration-management/set-configuration-values.html
```
# 设置某个配置
php bin/magento config:set path value
# 查看某个配置
php bin/magento config:show path
```

数据库的优先级会更高。

只要数据库里有记录，不管值是 empty 还是 null 都会覆盖 config.xml

修改过配置项的值后，需要清空或刷新缓存才会生效（不论是 config.xml 的配置还是数据库里的配置）。

### 在后台加上配置项

通常是写在模块的 etc/adminhtml/system.xml 文件里

后台的配置也是用上面额方法获取配置的值，后台配置的默认值也是写在 etc/config.xml 文件里

一个例子
```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Config:etc/system_file.xsd">
    <system>
        <section id="test_section" showInDefault="1" showInWebsite="1" showInStore="1">
            <group id="test_group" translate="label" showInDefault="1" showInWebsite="1" showInStore="1" sortOrder="11">
                <label>test group</label>
                <field id="test_field" translate="label" type="textarea" sortOrder="1" showInDefault="1" showInWebsite="1" showInStore="1">
                    <label>test field</label>
                    <comment>test comment</comment>
                </field>
            </group>
        </section>
    </system>
</config>

```

参考
https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/files/config-reference-systemxml.html


### 配置里的加密字段

加密字段，就是在后台页面里不会直接显示内容，而是显示 `*****` ，即使用命令行获取字段内容也是返回 `*****`

etc/system.xml 里的配置，注意 type 需要设成 obscure
```xml
<field id="password" translate="label" type="obscure" sortOrder="25"  showInDefault="1" showInWebsite="1" showInStore="1">
    <label>Password</label>　　　　　　　　　　　　　　　　　　
    <backend_model>Magento\Config\Model\Config\Backend\Encrypte</backend_model>
    <validate>required-entry</validate>
</field>
```

在代码里这样获取
```php
$scopeConfig = $objectManager->get(\Magento\Framework\App\Config\ScopeConfigInterface::class);
$secret = $scopeConfig->getValue('sales_email/general/teste_ncrypted_2'); // 这是加密后的字符串
var_dump($secret);
$encryptor = $objectManager->get(\Magento\Framework\Encryption\Encryptor::class); // 这才是有效的内容
$secret = $encryptor->decrypt($secret);
var_dump($secret);
```

<!--

block -> ui_component -> system.xml

ui_component的文档
https://developer.adobe.com/commerce/frontend-core/ui-components/

后台配置的文档
https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/files/config-reference-systemxml.html
后台配置页的Controller
vendor\magento\module-config\Controller\Adminhtml\System\Config\Edit.php
后台配置页的 layout 文件
vendor\magento\module-config\view\adminhtml\layout\adminhtml_system_config_edit.xml
后台配置页的block文件
vendor\magento\module-config\Block\System\Config\Edit.php
vendor\magento\module-config\Block\System\Config\Form.php
后台配置页的phtml文件
vendor\magento\module-config\view\adminhtml\templates\system\config\edit.phtml
vendor\magento\module-backend\view\adminhtml\templates\widget\form.phtml


修改完 app/etc/config.php 或 app/etc/env.php 后要运行这句
php bin/magento app:config:import
其实运行 setup:upgrade 更保险，但 app:config:import 速度更快
这是把配置导入数据库
开发模式下 运行 c:c 应该也可以


-->

## 前端

<!--


vendor\magento\framework\View\Result\Page.php render
这个页面会大致分成这几个部分
requireJs
headContent
headAdditional
htmlAttributes
headAttributes
bodyAttributes
loaderIcon
layoutContent
其中 layoutContent 是最重要的部分


用到的前端框架或库
    AMD 和 require
    jquery
        jQuery.Deferred
    jquery-ui
        jquery-ui 的 widget
            通常直接写在 view/frontend/web/js 目录下
    underscore
    knockoutjs
        knockoutjs 的模板又是怎样的？
    LESS (Leaner Style Sheets)
    来自 magento2 的 uiComponent



vendor\magento\module-ui\view\base\web\js\lib\core\class.js
vendor\magento\module-ui\view\base\web\js\lib\core\element\element.js
vendor\magento\module-ui\view\base\web\js\lib\core\collection.js

uiComponent 和 uiCollection 是一样的
uiComponent 继承自 uiElement
uiElement 继承自 uiClass

uiClass 是普通的类
uiElement 可以算是 knockoutjs 里的视图模型了

uiCollection:   'Magento_Ui/js/lib/core/collection', vendor\magento\module-ui\view\base\web\js\lib\core\collection.js
uiComponent:    'Magento_Ui/js/lib/core/collection', vendor\magento\module-ui\view\base\web\js\lib\core\collection.js
uiElement:      'Magento_Ui/js/lib/core/element/element', vendor\magento\module-ui\view\base\web\js\lib\core\element\element.js
uiClass:        'Magento_Ui/js/lib/core/class', vendor\magento\module-ui\view\base\web\js\lib\core\class.js

uiElement 和 uiClass 都有用到 underscore 的 extend 方法

uiElement 中的 template 就是纯粹的 html 文件了

uiRegistry
vendor\magento\module-ui\view\base\web\js\lib\registry\registry.js


define 和 require 这两个函数是不一样的。。。

requirejs 模块加载(require)及定义(define)

underscore lib\web\underscore.js
mageUtils   lib\web\mage\utils\main.js
mage/utils/wrapper   lib\web\mage\utils\wrapper.js
mage/translate lib\web\mage\utils\template.js

uiEvents vendor\magento\module-ui\view\base\web\js\lib\core\events.js
links vendor\magento\module-ui\view\base\web\js\lib\core\element\links.js
uiRegistry vendor\magento\module-ui\view\base\web\js\lib\registry\registry.js

uiClass 好像也是继承自 underscore 
uiClass 好像和 mageUtils 和 mage/utils/wrapper 密切相关
而 mageUtils 和 mage/utils/wrapper 则是来自 underscore
mageUtils 里包含了
    objects lib\web\mage\utils\objects.js
    template lib\web\mage\utils\template.js
objects 里又包含了 ko

knockout lib\web\knockoutjs\knockout.js
lib\web\requirejs\require.js

要留意模块里的这个文件 requirejs-config.js

这是另一个重要的 requirejs-config.js
vendor\magento\module-theme\view\base\requirejs-config.js

会把各个主题和模块里的 requirejs-config.js 文件合并成一个单独的 requirejs-config.js

在加载 lib\web\requirejs\require.js 之前，会有这一段 js 是用来指示 js 的加载路径的
<script>
var BASE_URL = 'https\u003A\u002F\u002Fshop\u002Dlocalhost-magento\u002F';
var require = {
    'baseUrl': 'https\u003A\u002F\u002Fshop\u002Dlocalhost-magento\u002Fstatic\u002Fversion1669169968\u002Ffrontend\u002Flocaldev\u002Fstandard\u002Fen_US'
};
</script>

这是第一个引入的 js 文件
lib\web\requirejs\require.js
pub\static\frontend\localdev\standard\en_US\requirejs\require.js

这是第二个引入的 js文件
static/frontend/localdev/standard/en_US/mage/requirejs/mixins.js

这是第三个引入的 js文件
static/frontend/localdev/standard/en_US/requirejs-config.js

输出 requirejs 全部的配置项
requirejs.s.contexts._.config


mage 开头的前端文件 是来自这个文件夹的
lib\web\mage

mageUtils   lib\web\mage\utils\main.js
mage/utils/wrapper   lib\web\mage\utils\wrapper.js
mage/translate lib\web\mage\utils\template.js


knockoutjs 这个的视图是怎么实现的？

如果开了生产模式，且完成构建后，这个才是页面第一个加载的js，这是一个经过合并的js文件
这个js会加载 requirejs 和 一些 config ，然后又会加载一些 公共的模块，像 jq 这些
https://magento.local/static/version1702444490/_cache/merged/bb6ac75328fcb226b1c39f8031afeb03.min.js
总而言之 requirejs 是第一个加载的 js 库


每个component都有自己独立的template，knockoutjs会把template动态渲染到页面上。
但也由于是动态异步渲染，template的元素渲染完成的时间很难掌握，想用jquery操作渲染完成后的DOM就成了难题。
knockoutjs并不鼓励用jquery操作它渲染出来的DOM，但丰富的jquery插件并不对knockoutjs友好，使用jquery几乎不可避免。
要让jquery操作knockoutjs的DOM关键在于template渲染完成后主动向外发出通知，jquery再截获通知。
渲染的核心代码在以下位置:
vendor/magento/module-ui/view/base/web/js/lib/ko/template/renderer.js


ko 的文档里提到了三种模板引擎
    ko 自身的
        大致分成四部分
            html代码 -> 通常写在 views/templates ， 就是 phtml 文件
                例子
                    <div name="coupon-wrapper" data-bind="scope: 'coupon-wrapper'" class="coupon-wrapper">
                    &lt;!-- ko template: getTemplate() --&gt;&lt;!-- /ko --&gt;
                    </div>
            js模板(view) -> 通常写在 views/web/template ， 就是 html 文件，通常由 view model 通过 ajax 加载
            js代码(model) -> 通常写在 views/web/js/model
            js代码(view model) -> 通常写在 views/web/js/view
                通常 view 和 view model 是一一对应的
        模板可以嵌套
        模板可以都写在一个文件里
    jQuery-tmpl
        这是一个 jq 的插件，已经停止更新， magento2 里也没有用到
        可以用 JsRender 替代
            JsRender 也是 jq 的插件
    underscore 的 模板引擎

Knockout 三大核心功能：
    监控属性（Observables）和依赖跟踪（Dependency tracking）
    声明式绑定（Declarative bindings）
    模板（Templating）

Knockout 使用 Model-View-View Model (MVVM) 模式
    Model
    View Model
    View


全局 global
网站 website
商店 store
商店视图 store view

global website store 这三个是一个树形的结构
global -> website -> store

store view 是相对独立的，
store view 应用在 store 里
store view 类似于皮肤或主题的概念
切换语言的时候就是在切换 store view

https://docs.magento.com/user-guide/stores/stores-all-stores.html

还有这两个
scope
store_groups

scope n. 范围

scope 在 magento2 里通常是指配置的作用范围
就是获取哪一级的配置
设置哪一级的配置这类
https://experienceleague.adobe.com/docs/commerce-admin/config/scope-change.html
就是这几个层级
global
website
store
store view
就是指 core_config_data 中的 scope


store_groups 是一个表名
Web Site is mapped to the store_website table in the database.
Store is mapped to the store_group table in the database.
Store View is mapped to the store table in the database.
https://magento.stackexchange.com/questions/318044/magento-2-whats-the-difference-between-store-and-group

三个相关的表
store_website -> website
    website_id
    code
    name
    sort_order
    default_group_id
    is_default
store_group -> store
    group_id
    website_id
    code
    name
    root_category_id
    default_store_id
store -> store view
    store_id
    code
    website_id
    group_id
    name
    sort_order
    is_active

store view 是根据 store 表中的 code 区分的
一般语境下的 store code 是指 store 表中的 code
一般语境下的 store id 是指 store 表中的 store_id

scope 字段表示配置项的作用域类型，它是一个字符串，有三种可能的取值： 
    default   
        表示全局默认配置。
        对整个 Magento 实例生效（除非被更具体的 scope 覆盖）。
        此时 scope_id 必须为 0。
    websites   
        表示该配置针对某个网站（Website）。
        在 Magento 中，一个 Website 可以包含多个 Store（商店视图组）。
        此时 scope_id 是对应 Website 的 ID（可在 store_website 表中查到）。
    stores   
        表示该配置针对某个商店视图（Store View）。
        Store View 通常用于多语言或多地区展示。
        此时 scope_id 是对应 Store View 的 ID（可在 store 表中查到）。
scope_id 是一个整数，表示在指定 scope 下的具体实体 ID：
    scope
        default → 固定为0
        websites → Website 的 ID → store_website.website_id
        stores → Store View 的 ID → store.store_id
Magento 在读取配置时，会按照以下优先级顺序查找（从高到低）： 
    Store View (stores) → 最具体，优先级最高  
    Website (websites)  
    Default (default) → 最通用，优先级最低

scope 决定“在哪一级生效”
scope_id 决定“具体是哪一个”


这几个词汇，在文档里也很混乱。。。
store
store group
store view


store参数的优先级，这个是决定 store view 的
web
    URL 路径 > GET 参数（___store）> Cookie（store）
GraphQL
    Header（Store）
rest
    URL 路径 > Header（Store）

还有一个服务端的环境变量 MAGE_RUN_CODE

在 Magento 2 的 Web 前端路径中加入 Store Code，
核心方法是通过后台配置开启一个原生选项。
这是 Magento 2 的标准做法，操作路径如下：
    登录 Magento 后台。
    导航至 Stores > Settings > Configuration。
    在左侧面板中，展开 General，然后选择 Web。
    展开 Url Options 部分。
    找到 Add Store Code to Urls 字段。



content
    elements
        pages
        blocks
        widgets
对应在数据库里的表
cms_page
    row_id
    page_id
    created_in
    updated_in
    title
    page_layout
    meta_keywords
    meta_description
    identifier
    content_heading
    content
    creation_time
    update_time
    is_active
    sort_order
    layout_update_xml
    custom_theme
    custom_root_template
    custom_layout_update_xml
    custom_theme_from
    custom_theme_to
    meta_title
cms_block
    row_id
    block_id
    created_in
    updated_in
    title
    identifier
    content
    creation_time
    update_time
    is_active
widget_instance
    instance_id
    instance_type
    theme_id
    title
    store_ids
    widget_parameters
    sort_order

pages 完整的 CMS 页面（比如关于我们、常见问题、自定义着陆页
blocks 可复用的内容片段（如页脚版权、促销横幅、侧边栏内容）
widgets 提供一种可视化、可配置的方式来在页面中插入动态或静态内容
pages 和 blocks 还比较容易理解
widgets 本质上是一段配置，内容来自 blocks

页面上的内容来源
    源码
    content 的 pages 或 blocks
    store 的 config (core_config_data)
    其它位置的配置
        例如这个位置也可以插入html代码 其实这个也是保存在 core_config_data
            content -> Design -> Configuration -> Other Settings -> HTML Head -> Scripts and Style Sheets
    通过 ajax 加载其它外部内容



pub\static\frontend\LocalDev\standard\en_US\requirejs-config.js
pub\static\area\开发商\主题\语言包\前端的文件

areaCode
    global
    frontend
    adminhtml
    doc
    crontab
    webapi_rest
    webapi_soap
    graphql

doc 也是一个有效的区域代码，但它并非 Magento 2 核心框架的默认配置。
它是一个保留关键词，通常由第三方模块或自定义扩展用于管理其内部的文档、帮助页面或说明性资源。在日常开发中，极少会用到它。


areaCode 的值在这个位置
vendor\magento\framework\App\Area.php

$areaList = $objectManager->get(\Magento\Framework\App\AreaList::class);
foreach (array_unique(array_push($areaList->getCodes(), \Magento\Framework\App\Area::AREA_GLOBAL))
     as $areaCode) {
    echo $areaCode;echo PHP_EOL;
}

文档里没有提到 doc
soap 的存在感比较低，似乎很少会用到

https://developer.adobe.com/commerce/php/architecture/modules/areas/


一次输出全部 Area 的 di:info ，写在文件里就能顺利运行，在命令行里就只能运行一次
php -d xdebug.start_with_request=yes -a <<-'EOF'

try {
// 引入 magento2 的引导文件
require __DIR__ . '/app/bootstrap.php';
// 创建一个应用对象
$application = new \Magento\Framework\Console\Cli('Magento CLI');
// 获取一个对象管理器
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
// 这两句主要用在 git for windows 的环境下，主要用在 php -a
putenv('COLUMNS=80');
putenv('LINES=50');
// 允许执行多个命令，不然会只执行一个命令然后直接 exit
$application->setAutoExit(false);


$areaList = $objectManager->get(\Magento\Framework\App\AreaList::class);
$areaListCodes = $areaList->getCodes();
array_push($areaListCodes, \Magento\Framework\App\Area::AREA_GLOBAL);
foreach (array_unique($areaListCodes)
     as $areaCode) {
    echo $areaCode;echo PHP_EOL;
    if ($areaCode !== \Magento\Framework\App\Area::AREA_GLOBAL) {
        $areaOmConfiguration = $objectManager
            ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
            ->load($areaCode);

        $objectManager->configure($areaOmConfiguration);

        $objectManager->get(\Magento\Framework\Config\ScopeInterface::class)
            ->setCurrentScope($areaCode);
    }

    $command = 'magento dev:di:info Magento\Framework\GraphQl\Query\ResolverInterface';
    $application->run(new \Symfony\Component\Console\Input\ArgvInput(explode(' ', $command)));
}

} catch (\Throwable $e) {
    echo join(PHP_EOL, [
        $e->getFile() . ':' . $e->getLine(),
        $e->getMessage(),
        $e->getTraceAsString(),
    ]);
}

EOF

php bin/magento dev:di:info 当前的版本只能输出 GLOBAL area

虽然也有pr可以输出其它 area 
https://github.com/magento/magento2/issues/38758
但我需要一次输出全部 area 的
这个似乎在 2.4.8 更新了

后台的渲染逻辑会不会和前台不一样？


ui_component的文档
https://developer.adobe.com/commerce/frontend-core/ui-components/

ui_component 的加载始于 layout.xml 中的声明，在布局生成阶段由 UiComponent 生成器特殊处理并创建 PHP 对象
与普通 Block 在服务器端的渲染路径（toHtml -> 模板）不一样

后台配置的文档
https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/files/config-reference-systemxml.html


block -> ui_component -> system.xml

ui_component 需要现在 view/adminhtml/ui_component 文件夹下 定义
view/adminhtml/ui_component/admin_usage_notification.xml
再在 view/adminhtml/layout 的 xml 文件里声明，类似于 声明 block
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceContainer name="content">
            <uiComponent name="admin_usage_notification">
                <visibilityCondition name="can_view_admin_usage_notification" className="Magento\AdminAnalytics\Model\Condition\CanViewNotification"/>
            </uiComponent>
        </referenceContainer>
    </body>
</page>


在 phtml 文件中，可以像这样获得前端资源的路径
$iconHeart = $block->getViewFileUrl('Magento_Catalog::images/icons/icon-heart.svg');

盲点还有很多盲点
    magento2 的 xml 是如何合并的？
    indexer 的 on save 是怎么运行的？
    队列是怎么运行的？
    css 是怎么加载的？
        除了写在 layout.xml 这种。。。
        在 block 里加载也可以。。。
    如何把 参数 传递进 block
        setData 这类方法
        在 block 中查数据库
    block 之间的嵌套式如何实现的
        xml 文件要有对应的声明
        在 phtml 文件里这样调用
            <?= $block->getChildHtml('checkout_cart_empty_widget') ?>
其实还有很多
在后台的 Content 似乎也能直接修改视图

一个block可以对应多个模板，在 block 的这个方法里修改模板
vendor\magento\framework\View\Element\Template.php
    public function setTemplate($template)
    {
        $this->_template = $template;
        return $this;
    }


像这类标签里的内容，是有什么作用的？
<script type="text/x-magento-init">
这个标签里的代码似乎都是 json
这里的 json 数据似乎会加载到 对应 模块 里的 config 变量里
html标签中的data-mage-init属性似乎也有类似的作用
https://developer.adobe.com/commerce/frontend-core/javascript/init/

通常会和 jqui 的 widget 或 magento 的 ui 配合来用


如果是通过 ajax 加载的 x-magento-init ，需要用jq选中对应的节点，然后触发 contentUpdated 事件
类似于这样 $(this).trigger('contentUpdated');

用在 define 类型的 js 文件里
模块名定义在 主题或模块的这个文件里 requirejs-config.js

例子
这是 define 的定义
define(['jquery'], function($)
{
     return function(config, element)
     {
        console.log(element);
        console.log(config);
     };
});
这是 requirejs-config.js
var config = {
    map: {
        '*': {
                'carousel': 'js/carousel'
            }
        }
};
这是 config
<script type="text/x-magento-init">
    {
        "#<carousel_name>": {
            "carousel": {"option": value}
        },
        "*": { // 如果是星号，则不绑定节点
            "carousel": {"option": value}
        }
    }
</script>
这是写在 html标签中的data-mage-init属性
<div data-mage-init='{"carousel":{"option": value}}'>




data-mage-init 属性是一种在 Magento 2 中初始化 JavaScript 的方法。
它允许你在 HTML 元素上指定一个 JSON 对象，该对象包含要调用的 RequireJS 模块的名称和配置参数。
例如，如果你有一个 HTML 元素如下：
<div id="example" data-mage-init='{"js/example": {"a": "Hello from attribute"}}'></div>
那么当页面加载时，Magento 会自动调用 js/example 这个 RequireJS 模块，
并传递 {“a”: “Hello from attribute”} 这个 JSON 对象作为配置参数。
你可以在 js/example 模块中使用这个参数来实现你的逻辑。
例如，你可以在 js/example 模块中这样定义：
define ( [ 'jquery' ], function ($) {
    'use strict' ;
    return function (config) {
        console. log ( config ); // will output {a: "Hello from attribute"}
        alert ( config .a); // would be equal to alert ( "Hello from attribute" );
    }
});
这样，你就可以在 HTML 元素上使用 data-mage-init 属性来初始化 JavaScript，而不需要在模板中插入 <script> 标签。
这样可以使你的代码更简洁和可维护。

在这两个文件里把 <script type="text/x-magento-init"> 和 data-mage-init属性的json数据加载到对应的模块里
lib\web\mage\apply\main.js
lib\web\mage\apply\scripts.js

如何获取 data-mage-init 里的值？


这几个文件的加载顺序猜测是这样的
vendor\magento\module-theme\view\frontend\requirejs-config.js
    lib\web\mage\bootstrap.js
        lib\web\mage\apply\main.js
            lib\web\mage\apply\scripts.js
            apply 方法，在这个方法里会加载全部的 uiComponent

这个目录下的文件应该就是magento2的js文件了
lib\web\mage

这似乎也是一份重要的js文件
lib\web\mage\mage.js


/** @var \Magento\Framework\View\TemplateEngine\Php $this */

在 phtml 文件里获取其它 block
/** @var \Magento\Cms\Block\Page */
$cmsBlockPage = $block->getLayout()->createBlock(\Magento\Cms\Block\Page::class);

在 phtml 文件里获取配置
$scopeConfig = $block->getConfig();
$value = $scopeConfig->getValue('configPath', 'scope_store');
需要在 block 里暴露 scopeConfig 对象
/**
 * @return \Magento\Framework\App\Config\ScopeConfigInterface
 */
public function getConfig()
{
    return $this->scopeConfig;
}

在 phtml 文件里获取 cms 页面的html代码
/** @var \Magento\Cms\Block\Page */
$cmsBlockPage = $block->getLayout()->createBlock(\Magento\Cms\Block\Page::class);
$cmsBlockPage->unsetData('page');
$cmsBlockPage->setData('page_id', 'page_id');
// $cmsBlockPage->setData('page_id', $block->getConfig()->getValue(\Magento\Cms\Helper\Page::XML_PATH_NO_ROUTE_PAGE)); // 获取默认的404页面
$cmsPage = $cmsBlockPage->getPage();
printf('<h1>%s</h1>%s', $cmsPage->getContentHeading(), $cmsPage->getContent());


magento2 的分层
表示层 -> 就是前端 + 控制器
服务层 -> 就是 Api 里的文件，还有就是 rest soap graphql
域层 -> 就是业务逻辑？散落在模块的各个位置？
持久层 -> Model 里的文件？
https://developer.adobe.com/commerce/php/architecture/layers/



在加载 lib\web\requirejs\require.js 之前，会有这一段 js 是用来指示 js 的加载路径的
<script>
var BASE_URL = 'https\u003A\u002F\u002Fshop\u002Ddev.magento.com\u002F';
var require = {
    'baseUrl': 'https\u003A\u002F\u002Fshop\u002Ddev.magento.com\u002Fstatic\u002Fversion1669169968\u002Ffrontend\u002FMagento\u002Fstandard\u002Fen_US'
};
</script>

这是第一个引入的 js 文件
lib\web\requirejs\require.js
pub\static\frontend\Magento\standard\en_US\requirejs\require.js

这是输出 html 的流程
page_layout -> layout -> templates
大致就是先读取 page_layout 和 layout
然后根据配置加载 block 和 templates
然后调用 block 的 _toHtml 方法

前端 大致的 加载 流程
    假设已经输出了 完整的html
        先加载两个全局变量 BASE_URL require
        再依次加载这三份文件
            requirejs/require.js requirejs库
            requirejs/mixins.js requirejs的插件
            requirejs-config.js requirejs的配置，这个文件是由各个主题和模块里的 requirejs-config.js 文件合并而成的
                requirejs-config.js 会指示各个模块的加载路径
                目测会按以下顺序加载模块
                    knockoutjs
                    mage/utils/main 这个应该是来自 magento2 的模块，在这个模块里会加载 underscore
                    mage/requirejs/resolver 这个应该是来自 magento2 的模块
                    jquery-ui 在这个模块里会加载 jquery


require('knockout');
require('knockout').components

require('knockout').utils.domData


require('mageUtils')

这样可以找到对应的 ui component ，问题在于 name 比较长，问题也在于如何找到对应的 name
require('uiRegistry').get('sales_order_shipment_grid.sales_order_shipment_grid.listing_top.listing_filters')
require('uiRegistry').get('sales_order_shipment_grid.sales_order_shipment_grid.listing_top.fulltext')

输出全部 ui component
require('uiRegistry').filter(function(a){console.log(a)})

require('uiRegistry').filter(function(a){
    if (a.name) console.log(a.name); else console.log(a);
    // 这里输出的 name ，可以用在这里 require('uiRegistry').get(name) 的 name
    // 这里输出的 component ，可以用在这里 require(component)();
})

如何通过 ui component 找到对应的 dom 节点 ？
    没有好的方法，只能遍历dom
如何通过 dom 节点找到对应的 ui component ？
    没有好的方法，只能遍历dom
如何判断一个 dom节点有没有绑定 ui component ？
    用 ko.contextFor 这个方法



这种输出的一般是 UiClass 对象
require('Payment/js/view/payment/method-renderer')();


KnockoutJS 其实是有多少种运行方式的？
    Bindings 如果没有组件的状态下，视图模型（viewModel）会应用在全局的组件中，猜测一个页面只会有一个 ko.applyBindings 生效
    Components 组件， Components 和 Bindings 可以同时使用，但全局的视图模型依然只能有一个。。。

在 KnockoutJS 中，data-bind="scope: 'cart_content'" 这段代码用于创建一个新的绑定上下文（binding context）。
这里的 'cart_content' 是一个已注册的组件的名称，
它告诉 KnockoutJS 在当前 DOM 元素及其子元素中应用这个组件的视图模型（ViewModel）。

KnockoutJS 的组件（component）分成两部分
    viewModel 视图模型
    template 模板

KnockoutJS 的 API 没有直接提供获取所有组件列表的方法


这个好像只要节点是正常的都会输出一个全局的 ko 对象
require('knockout').contextFor(jQuery("[id='cart']")[0]);

如果节点有绑定 ko ，那么输出的 $data 会有数据
ko.contextFor(document.getElementById('test'))
ko.contextFor(document.getElementById('test1'))

如果存在对应的组件名就会输出对应的对象，如果没有怎输出null
ko.components.get('message-editor', function(a){console.log(a)});

ko.contextFor(document.getElementsByClassName('liveExample'))

用于判断组件名是否存在，但在 magento2 里似乎没有效果
require('knockout').components.isRegistered('minicart_content');

遍历dom节点，
(function(ko, root) {
class Particle {
    constructor(ele) {
        this.ele = ele;
        this.koBindingContext = null;
        this.component = null;
        this.name = null;
        let bindingContext = ko.contextFor(this.ele);
        if (bindingContext && bindingContext.$data) {
            this.koBindingContext = bindingContext;
            let $data = this.koBindingContext.$data;
            if ($data.component) {
                this.component = $data.component;
            }
            if ($data.name) {
                this.name = $data.name;
            }
        }
        this.children = [];
    }
    addChild(particle) {
        this.children.push(particle);
    }
}

let traverseDOM = function(parentsElement, result) {
    if (!parentsElement) {
        return result
    }
    let currentElement = parentsElement.firstElementChild;
    while (currentElement) {
        // console.log(currentElement);
        let subresult = traverseDOM(currentElement, new Particle(currentElement));
        result.addChild(subresult);
        currentElement = currentElement.nextElementSibling
    }
    return result;
};

let result = traverseDOM(root, new Particle(root));
console.log(result);

})(require('knockout'), jQuery('#maincontent .payment-methods')[0])
// document.body
// jQuery('#maincontent .payment-methods')[0]
// 如果不是 require 环境，就直接的 ko 就可以了
// document.getElementById('test')
// document.getElementsByClassName('test')
// 直接用 document.body 输出的对象会非常大，最好先限定一下范围


用审查元素里的 事件侦听器 也能通过节点找到对应的js代码

// 确保 customerData 加载完后执行的方法
require([
    'jquery',
    'Magento_Customer/js/customer-data'
], function($, customerData) {
    $(document).ready(function() {
        var cacheKey = 'wishlist';
        var cData = customerData.get(cacheKey);
        customerData.getInitCustomerData().done(function() { // 加载完后执行
            let wishlist = cData();
            if (wishlist && Object.keys(wishlist).length > 0) { // 加载了有数据
                if (wishlist.wishlist_itemIds) {
                    if ($('.wishlist .item').length != wishlist.wishlist_itemIds.length) {
                        customerData.reload(cacheKey);
                    }
                } else {
                    customerData.reload(cacheKey);
                }
            } else {
                customerData.reload(cacheKey);
            }
        });
    });
});

获取 customer-data
require('Magento_Customer/js/customer-data').get('customer')()
刷新全部 customer-data
require('Magento_Customer/js/customer-data').reload()
刷新一部分 customer-data
require('Magento_Customer/js/customer-data').reload('wishlist')
刷新 customer-data 可以避免重新登录

刷新时会请求这个地址
https://localhost/customer/section/load/?_=1715824421237

请求达到的方法
vendor\magento\module-customer\Controller\Section\Load.php
execute

\Magento\Customer\Controller\Section\Load::class 里有一个
sectionPool 属性
这个属性有一个 getSectionData 方法

sectionPool 的位置
\Magento\Customer\CustomerData\SectionPool::class;
vendor\magento\module-customer\CustomerData\SectionPool.php
sectionPool 里有一个 sectionSourceMap 属性

sectionSourceMap 是一个数组
数组里的对象都有一个 getSectionData 方法
sectionSourceMap 数组里的对象通过 di.xml 里声明的
vendor\magento\module-customer\etc\frontend\di.xml

customer的数据来自这个类
\Magento\Customer\CustomerData\Customer::class
原始的类里只有这三个属性
    fullname
    firstname
    websiteId

在 localstorage 里有一份 customer 数据
    JSON.parse(window.localStorage['mage-cache-storage']);
在 cookie 里也有一份 customer 数据
    JSON.parse(jQuery.cookie('section_data_ids'));
    JSON.parse(decodeURIComponent(document.cookie.split('; ').find(row => row.startsWith('section_data_ids')).split('=')[1]));

window 对象里也有一份 customer 数据，但不是每个页面都有
    window.customerData
    window.checkoutConfig.customerData

checkout页面中的customerData是由 js 生成
js 的数据用 这样的形式输出到 html 里
vendor/magento/module-checkout/view/frontend/templates/onepage.phtml
<?php
$serializedCheckoutConfig = /* @noEscape */ $block->getSerializedCheckoutConfig();
$scriptString = <<<script
    window.checkoutConfig = {$serializedCheckoutConfig};
    // Create aliases for customer.js model from customer module
    window.isCustomerLoggedIn = window.checkoutConfig.isCustomerLoggedIn;
    window.customerData = window.checkoutConfig.customerData;
script;
?>

vendor/magento/module-checkout/Controller/Index/Index.php
vendor/magento/module-checkout/view/frontend/templates/onepage.phtml
vendor/magento/module-checkout/Block/Onepage.php getCheckoutConfig
\Magento\Checkout\Model\CompositeConfigProvider getConfig
    vendor\magento\module-checkout\etc\frontend\di.xml
        configProviders
            Magento\Checkout\Model\DefaultConfigProvider getConfig
                customerData -> CustomerInterface->__toArray
            Magento\Checkout\Model\Cart\CheckoutSummaryConfigProvider
            Magento\Checkout\Model\PaymentCaptchaConfigProvider
-->

## 缓存

<!--

### 构建的缓存

generated
pub

### 运行时的缓存

cache
varnish

这些文件都分别有哪些作用？
var/di/*
var/generation/
var/cache/
var/page_cache/
var/view_preprocessed/
var/composer_home/cache/
var/tmp/
generated/code/
generated/metadata/
pub/static/*


查看缓存是否有启用，可以用这个命令来查看缓存的key
php bin/magento cache:status
一共会输出两列，第一列是缓存的key，第二列是缓存的状态，1是启用，0是禁用

清除全部缓存
php bin/magento cache:clean

禁用全部缓存
php bin/magento cache:disable

启用全部缓存
php bin/magento cache:enable

刷新特定缓存
php bin/magento cache:flush 缓存的key

清除特定缓存
php bin/magento cache:clean 缓存的key

禁用特定缓存
php bin/magento cache:disable 缓存的key

启用特定缓存
php bin/magento cache:enable 缓存的key

刷新特定缓存
php bin/magento cache:flush 缓存的key


AdminPortal 管理缓存的位置，这里可以直接刷新缓存
System -> Tools -> Cache Management
在这个页面里还有三个附件缓存是没法通过命令行操作的
Additional Cache Management
Flush Catalog Images Cache -> Pregenerated product images files
    vendor\magento\module-backend\Controller\Adminhtml\Cache\CleanImages.php
Flush JavaScript/CSS Cache -> Themes JavaScript and CSS files combined to one file
    vendor\magento\module-backend\Controller\Adminhtml\Cache\CleanMedia.php
Flush Static Files Cache -> Preprocessed view files and static files
    vendor\magento\module-backend\Controller\Adminhtml\Cache\CleanStaticFiles.php

可以使用这样的奇技淫巧来刷新静态文件的缓存
php -a <<- 'EOF'
try {
require __DIR__ . '/app/bootstrap.php';
$bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
$objectManager = $bootstrap->getObjectManager();
$eventManager = $objectManager->get(\Magento\Framework\Event\ManagerInterface::class);

$objectManager->get(\Magento\Catalog\Model\Product\Image::class)->clearCache();
$eventManager->dispatch('clean_catalog_images_cache_after');

$objectManager->get(\Magento\Framework\View\Asset\MergeService::class)->cleanMergedJsCss();
$eventManager->dispatch('clean_media_cache_after');

$objectManager->get(\Magento\Framework\App\State\CleanupFiles::class)->clearMaterializedViewFiles();
$eventManager->dispatch('clean_static_files_cache_afters');

} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
EOF

在 k8s 多个pod的环境下，这些操作是否有效？
在有 cdn 的环境下，这些操作是否有效？


$cacheManager->$objectManager->get(\Magento\Framework\App\CacheInterface::class);
$tags = []; // 虽然不知道为什么，但是这个值如果不设成空数组，那么 c:c 命令就无法清空这个位置的缓存
$lifeTime = 3600; // 有效时间
$cacheManager->save($data, $cacheKey, $tags, $lifeTime);
$cacheManager->load($cacheKey);
$cacheManager->remove($cacheKey);
$cacheManager->clean();


如何自定义一个缓存
    新建 etc/cache.xml
        <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Cache/etc/cache.xsd">
            <type name="full_page" translate="label,description" instance="Magento\PageCache\Model\Cache\Type">
                <label>Page Cache</label>
                <description>Full page caching</description>
            </type>
        </config>
        instance 就是新建的 CacheType
    新建一个 CacheType
        继承 \Magento\Framework\Cache\Frontend\Decorator\TagScope
        use Magento\Framework\App\Cache\Type\FrontendPool;
        use Magento\Framework\Cache\Frontend\Decorator\TagScope;

        class CacheType extends TagScope
        {
            const TYPE_IDENTIFIER = 'graphql_rate_limiting';

            const CACHE_TAG = 'GRAPHQL_RATE_LIMITING';

            /**
            * @param FrontendPool $cacheFrontendPool
            */
            public function __construct(FrontendPool $cacheFrontendPool)
            {
                parent::__construct(
                    $cacheFrontendPool->get(self::TYPE_IDENTIFIER),
                    self::CACHE_TAG
                );
            }
        }
    启用 cache ，
        修改 env.php 才可以实现默认启用缓存
            在 cache_types 数组里加上
                '<cache-type-id>' => 1
        或 用命令
            php bin/magento cache:enable cache-type-id
                运行命令后， env.php 里的注释会被删掉
        env.php 大概改成这样
        'cache' => [
            ...
            'frontend' => [
                ...
                '<frontend-id>' => [
                    'backend' => '<backend-type>',
                    'backend_options' => [
                        'server' => 'localhost',
                        'port' => '6379',
                        'database' => '9',
                        'compress_data' => '0'
                    ]
                ],
                ...
            ],
            ...
            'type' => [
                '<cache-type-id>' => ['frontend' => '<frontend-id>'],
            ],
        ]
        ...
        'cache_types' => [
            ...
            '<cache-type-id>' => 1
            ...
        ],

<cache-type-id> 要和 类的 TYPE_IDENTIFIER 一致
    全部小写，单词用 _ 分隔
<frontend-id> 似乎没有要求，一般是 <cache-type-id>+_frontend
<backend-type> 是类名，一般填
    Magento\\Framework\\Cache\\Backend\\Redis
    或
    Cm_Cache_Backend_Redis

    参考
        https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/implementation-playbook/best-practices/planning/redis-service-configuration
        https://developer.adobe.com/commerce/php/development/cache/partial/database-caching/
        https://developer.adobe.com/commerce/php/development/cache/partial/cache-type/


-->

## 发送邮件

### 使用模板

1. 新建模板
    - 在后台新建模板
        - 新建模板的位置
        ```
        MARKETING > Communications > Email Templates
        ```
        - 新建的模板会保存在 email_template 这个表里;
            ```
            SELECT * FROM email_template WHERE template_id = 256;
            ```
        - 新建后要记下 template_id
    - 通过代码新建模板
        1. 在 etc 下新建 email_templages.xml 文件
            ```xml
            <?xml version="1.0"?>
            <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Email:etc/email_templates.xsd">
                <template id="self_check_order_confirmation_email" label="Self Check Order Confirmation Eamil" file="self_check_order_confirmation_email.html" type="html" module="LocalDev_HelloModule" area="adminhtml"/>
            </config>
            ```
        1. 在 view/area代码/email 下新建模板文件，文件名和area代码要和 email_templages.xml 里的对应
            ```html
            <!--@subject {{var subject}}  @-->
            <p>{{var mail_content}}</p>
            ```
1. 在 php 的代码里这样调用
    ```php
    try {
        require __DIR__ . '/app/bootstrap.php';
        $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
        $objectManager = $bootstrap->getObjectManager();
        $areaCode = \Magento\Framework\App\Area::AREA_CRONTAB;
        $objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
        $objectManager->configure(
            $objectManager
                ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
                ->load($areaCode)
        );

        // 要有这句才会加载翻译
        $objectManager->get(\Magento\Framework\App\AreaList::class)->getArea($areaCode)->load(\Magento\Framework\App\Area::PART_TRANSLATE);

        $appConfig = $objectManager->get(\Magento\Framework\App\Config\ScopeConfigInterface::class);
        $transportBuilder = $objectManager->get(\Magento\Framework\Mail\Template\TransportBuilder::class);

        // 如果 templateIdentifier 是数字，会从数据库中的 email_template 表读取模板，值就是 email_template的 template_id
        // 如果 templateIdentifier 是字符串则会从文件中读取模板，值要和 email_templages.xml 里的 id 对应
        $templateIdentifier = 'self_check_order_confirmation_email';
        $templateVars = [
            'subject'   => '123',
            'mail_content' => '321'
        ];
        $templateOptions = [
            'area' => \Magento\Backend\App\Area\FrontNameResolver::AREA_CODE,  // 要和 email_templages.xml 里的 area代码 对应
            'store' => \Magento\Store\Model\Store::DEFAULT_STORE_ID,
        ];
        $sender = [
            'name' => $appConfig->getValue('trans_email/ident_general/name'),
            'email' => $appConfig->getValue('trans_email/ident_general/email'),
        ];
        $transportBuilder
            ->setTemplateIdentifier($templateIdentifier)
            ->setTemplateVars($templateVars)
            ->setTemplateOptions($templateOptions)
            ->setFrom($sender);
        $to = [
            '001@example.com',
            '002@example.com',
            '003@example.com',
        ];
        foreach ($to as $item) {
            $transportBuilder->addTo($item);
        }
        $transportBuilder->getTransport()->sendMessage();
    } catch (\Throwable $e) {
        echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
        echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
    }
    ```

<!--
可以在模板里加载其它模板
模板是没有缓存的

在模板里加上 header 和 footer ，要注意模板的 area
{{template area='frontend' config_path="design/email/header_template"}}
<p>{{var mail_content}}</p>
{{template config_path="design/email/footer_template"}}


$to = [
    '001' => '001@example.com',
    '002' => '002@example.com',
    '003' => '003@example.com',
];
foreach ($to as $name => $item) {
    $transportBuilder->addTo($item, $name);
}


$to = [
    '001 001@example.com',
    '002 002@example.com',
    '003 003@example.com',
];
foreach ($to as $item) {
    $message->addTo($item);
}


直接渲染模板
/** @var \Magento\Email\Model\Template\Filter */
$TemplateFilter = $objectManager->get(\Magento\Framework\Filter\Template::class);
$TemplateFilter->setVariables(['asd' => 123]);
$template = file_get_contents('template.html');
$html = $TemplateFilter->filter($template);

邮件的模板使用这个类
\Magento\Email\Model\Template\Filter
普通的模板使用这个类
\Magento\Framework\Filter\Template


根据模板id渲染，不发送邮件
$templateFactory = $objectManager->get(\Magento\Framework\Mail\Template\FactoryInterface::class);
$template = $templateFactory->get($templateIdentifier)
                ->setVars($templateVars)
                ->setOptions($templateOptions);
$content = $template->processTemplate();
echo $content;



magento2 的模板语法 在 2.3 有过一次大的更新

邮件模板的语法
https://developer.adobe.com/commerce/frontend-core/guide/templates/email


模板中，这样的语法会加载 布局的xml文件
{{layout handle="attach_invoice_grid" order=$order}} 这个指令。
它的作用是告诉系统：“请去加载一个名为 attach_invoice_grid 的布局句柄，并把当前的 $order 对象传递给它。
Magento 会寻找一个与句柄同名的 XML 文件来定义布局结构。
可以尝试用这样的命令找到对应的布局文件
find ./ -iname "*attach_invoice_grid*" -type f


{{css file="Vendor_EmailAttachments::css/email/attach/order-items.css"}}
即使指令中明确写的是 .css 扩展名，只要同名的 .less 文件存在，Magento 的邮件模板系统能够找到并处理它。
Magento 静态资源解析的一个内置回退机制。根据开发文档的说明，当系统根据指令路径找不到指定的 .css 文件时，它会自动搜索具有 .less 扩展名的同名文件。
它的查找逻辑是：
    第一步：精确查找 Vendor_EmailAttachments::css/email/attach/order-items.css。
    第二步（回退）：如果 .css 文件不存在，系统会查找同目录下的 Vendor_EmailAttachments::css/email/attach/order-items.less。



-->

### 不使用模板

```php
try {
    require __DIR__ . '/app/bootstrap.php';
    $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
    $objectManager = $bootstrap->getObjectManager();

    $areaCode = \Magento\Framework\App\Area::AREA_CRONTAB;
    $objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
    $objectManager->configure(
        $objectManager
            ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
            ->load($areaCode)
    );

    $message = $objectManager->get(\Magento\Framework\Mail\Message::class);
    $appConfig = $objectManager->get(\Magento\Framework\App\Config\ScopeConfigInterface::class);

    $message->setSubject('Hello from Bing');
    $message->setBodyHtml('<p>This is a test email sent by Bing using PHP mail function.</p>');
    // $message->setBodyText('This is a test email sent by Bing using PHP mail function.');
    $message->setFromAddress(
        $appConfig->getValue('trans_email/ident_general/email'),
        $appConfig->getValue('trans_email/ident_general/name')
    );

    $to = [
        '001@example.com',
        '002@example.com',
        '003@example.com',
    ];
    foreach ($to as $item) {
        $message->addTo($item);
    }

    (new \Laminas\Mail\Transport\Sendmail())->send(
        \Laminas\Mail\Message::fromString($message->getRawMessage())
    );
} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
```

### Transport

magento2 在默认情况下 使用 PHP 的 Sendmail 函数来发送邮件，就是调用系统里的 sendmail ，只能设置 host 和 port

magento2.3 之后也支持 smtp 了，在这个位置设置，可以选择 sendmail 和 smtp
```
Stores > Settings > Configuration > Advanced > System > Mail Sending Settings > Transport
```

magento2.3 之前的版本可以用这个模块来实现 SMTP 发送邮件
https://www.mageplaza.com/magento-2-smtp/

magento2 使用这个库来发送邮件的
https://github.com/laminas/laminas-mail

在本地测试邮件可以参考这篇文章《在Windows下配置PHP服务器》的这个章节 mailpit

sendmail 和 smtp 两种方式都可以用 mailpit 来测试， mailpit 可以忽略 smtp 的账号密码

<!--
可以用这个仓库来测试邮件的发送
- https://github.com/axllent/mailpit
- 启动命令
    ```
    mailpit --listen 127.0.0.1:8025 --smtp 127.0.0.1:25 --smtp-auth-accept-any --smtp-auth-allow-insecure
    ```
- 启动完后用浏览器访问 listen 的地址
- sendmail 和 smtp 两种方式都可以用 mailpit 来测试， mailpit 可以忽略 smtp 的账号密码

mailpit 的版本是 v1.20
邮件里如何加上附件？
-->

## 一些调试技巧

### 获取某一个对象

```php
// 从已存在的对象中获取
$logger = \Magento\Framework\App\ObjectManager::getInstance()->get(\Psr\Log\LoggerInterface::class);
// 新建一个
$logger = \Magento\Framework\App\ObjectManager::getInstance()->create(\Psr\Log\LoggerInterface::class);
// 获取一个普通的对象
/** @var \Magento\Sales\Model\ResourceModel\Order\CollectionFactory */
$orderCollectionFactory = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Sales\Model\ResourceModel\Order\CollectionFactory::class);
$orderId = 3068;
$orderCollection = $orderCollectionFactory->create();
$orderCollection->addFieldToFilter('entity_id', $orderId); // 可以修改条件
/** @var \Magento\Sales\Model\Order */
$order = $orderCollection->getFirstItem(); // $orderCollection->getItems(); // 获取集合
```

```php
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();

// 根据 customer id 或 email 获取 customer 对象
/** @var \Magento\Customer\Model\CustomerFactory */
$customerFactory = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Customer\Model\CustomerFactory::class);
$customer = $customerFactory->create()->load($customerID);
$customer = $customerFactory->create()->loadByEmail($email);

// 获取某个 customer 的购物车
$quote = $customer->getQuote();

// 获取某个 customer 最近成功支付的订单
/** @var \Magento\Sales\Model\ResourceModel\Order\CollectionFactory */
$orderCollectionFactory = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Sales\Model\ResourceModel\Order\CollectionFactory::class);
$orderCollection = $orderCollectionFactory->create();
$orderCollection->addFieldToFilter('customer_id', $customer->getId());
$orderCollection->addFieldToFilter('state', ['in' => [
    \Magento\Sales\Model\Order::STATE_PROCESSING,
    \Magento\Sales\Model\Order::STATE_COMPLETE
]]);
$orderCollection->setOrder('created_at');
$orderCollection->setPageSize(1);
$order = $orderCollection->getFirstItem();

// 根据 productId 获取 product 对象
/** @var \Magento\Catalog\Model\ResourceModel\Product\CollectionFactory */
$productCollectionFactory = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Catalog\Model\ResourceModel\Product\CollectionFactory::class);
$productCollection = $productCollectionFactory->create();
$productCollection->addFieldToFilter(
    'entity_id', ['in' => $productId]
    // 'sku', ['eq' => $sku]
);
$productCollection->setPageSize(1);
$product = $productCollection->getFirstItem();


/** @var \Magento\Catalog\Api\ProductRepositoryInterface */
$productRepository = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Catalog\Api\ProductRepositoryInterface::class);
$product = $productRepository->getById($productId);
$product = $productRepository->get($sku);
$product->getExtensionAttributes();
```

<!--
常用的对象
\Magento\Sales\Model\ResourceModel\Order\CollectionFactory
\Magento\Catalog\Model\ResourceModel\Product\CollectionFactory
\Magento\Customer\Model\CustomerFactory
\Magento\Quote\Model\QuoteFactory
shipment
payment
address
-->

### 在某一个位置写日志

```php
/** @var \Psr\Log\LoggerInterface */
$logger = \Magento\Framework\App\ObjectManager::getInstance()->get(\Psr\Log\LoggerInterface::class);
$logger->warning('=======flg debug=======', ['trace' => $a]);
$logger->warning('=======flg debug=======', ['trace' => $exception->getTrace(), 'msg' => $exception->getMessage()]);
$logger->warning('=======flg debug=======', ['trace' => debug_backtrace()]);

$logger = \Magento\Framework\App\ObjectManager::getInstance()->get(\Psr\Log\LoggerInterface::class);
$logger->warning('=======flg debug=======' . PHP_EOL . __FILE__ . ':' . __LINE__ . PHP_EOL, ['trace' => $a]);

$logger = \Magento\Framework\App\ObjectManager::getInstance()->get(\Psr\Log\LoggerInterface::class);
$logger->error('debugger ' . __FILE__ .':'.__LINE__, debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS));

try {
    if (isset($_COOKIE) && isset($_COOKIE['PHPSESSID']) && $_COOKIE['PHPSESSID'] =='k3o5vd1ggjo6k5rfd47') {
        $logger = \Magento\Framework\App\ObjectManager::getInstance()->get(\Psr\Log\LoggerInterface::class);
        $logger->error('debugger ' . __FILE__ .':'.__LINE__, debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS));
    }
} catch (\Throwable $e) {
    $logger = \Magento\Framework\App\ObjectManager::getInstance()->get(\Psr\Log\LoggerInterface::class);
    $logger->error('debugger ' . __FILE__ .':'.__LINE__, [$e->getFile(), $e->getLine(), $e->getMessage()]);
}
```

### 在某一个位置通过拼接的 sql 查询数据库

```php
/**
 * @var \Magento\Framework\App\ResourceConnection
 */
$conn = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Framework\App\ResourceConnection::class);
$conn = $conn->getConnection();
$select = $conn->select()
    ->from(['so' => $conn->getTableName('sales_order')], [
        'so.entity_id',
        'so.customer_id',
        'soi.fulfilment_end_at',
    ])
    ->joinLeft(
        ['soi' => $conn->getTableName('sales_order_item')],
        'so.entity_id=soi.order_id',
    );
$select->where("so.status = ?", \Magento\Sales\Model\Order::STATE_PROCESSING)
    ->where("soi.qty_fulfilled + soi.qty_disabled + soi.qty_markoff < soi.qty_invoiced")
    ->where("soi.fulfilment_start_at <= ? ", time());
$result = $conn->fetchAll($select);

// 直接运行 sql 语句
$conn = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Framework\App\ResourceConnection::class);
$result = $conn->getConnection()->query('SELECT TIMEDIFF(NOW(), UTC_TIMESTAMP);')->fetchAll();
$result = $conn->getConnection()->query("update sales_order set status = 'complete', state = 'complete' where entity_id = 123456;")->execute();
```

通过某一个模型的 collection 对象
```php
/** @var \Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection */
$collection = $collectionFactory->create();
$collection->addFieldToSelect(
    '*'
)->addFieldToFilter('customer_id', $customer->getId());
```

### 输出原始的 sql 语句

```php
/** @var \Magento\Framework\DB\Select $select */
echo $select->__toString();

/** @var \Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection $collection */
echo $collection->getSelect()->__toString();
echo $collection->getSelectSql(true);
```

### sql 的执行记录

加在这个文件里 app/etc/env.php 加上这段
```
'db_logger' => [
    'output' => 'file',
    'log_everything' => 1,
    'query_time_threshold' => '0.001',
    'include_stacktrace' => 0 // 改成1可以记录代码调用栈
],
```

日志会输出到这个文件里 var/debug/db.log

也可以通过命令行启用
```
php bin/magento dev:dev:query-log:enable
php bin/magento dev:dev:query-log:disable
```

### database profiler

启用 database profiler 后可以查看到一个请求里，执行了多少条sql，每条sql执行了多久，每条sql的参数是什么

修改 `app/etc/env.php`
```
    'profiler' => [
        'class' => '\Magento\Framework\DB\Profiler',
        'enabled' => true,
    ],
```

一个例子
```
    'db' => [
        'connection' => [
            'default' => [
                'host' => 'localhost',
                'dbname' => 'magento245',
                'username' => 'root',
                'password' => '1234',
                'model' => 'mysql4',
                'engine' => 'innodb',
                'initStatements' => 'SET NAMES utf8;',
                'active' => '1',
                'profiler' => [
                    'class' => \Magento\Framework\DB\Profiler::class,
                    'enabled' => true,
                ],
            ],
        'table_prefix' => '',
    ],
```

在 `$bootstrap->run($app)` 后面加上这一段，这是文档里的例子，其实可以把输出写入文件的
```php
/** @var \Magento\Framework\App\ResourceConnection $res */
$res = \Magento\Framework\App\ObjectManager::getInstance()->get('Magento\Framework\App\ResourceConnection');
/** @var Magento\Framework\DB\Profiler $profiler */
$profiler = $res->getConnection('read')->getProfiler();
echo "<table cellpadding='0' cellspacing='0' border='1'>";
echo "<tr>";
echo "<th>Time <br/>[Total Time: ".$profiler->getTotalElapsedSecs()." secs]</th>";
echo "<th>SQL [Total: ".$profiler->getTotalNumQueries()." queries]</th>";
echo "<th>Query Params</th>";
echo "</tr>";
foreach ($profiler->getQueryProfiles() as $query) {
    /** @var Zend_Db_Profiler_Query $query*/
    echo '<tr>';
    echo '<td>', number_format(1000 * $query->getElapsedSecs(), 2), 'ms', '</td>';
    echo '<td>', $query->getQuery(), '</td>';
    echo '<td>', json_encode($query->getQueryParams()), '</td>';
    echo '</tr>';
}
echo "</table>";
```

文档
https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/storage/db-profiler

### sql 语句最终的执行位置

```
通过 composer 安装的
vendor\magento\zendframework1\library\Zend\Db\Adapter\Abstract.php query
通过 github 安装的
vendor\magento\zend-db\library\Zend\Db\Adapter\Abstract.php query
```

### 写日志，并记录调用栈堆

```php
# region logsql
$logOpen = false;
// $logOpen = true;
$trace = debug_backtrace();
$basePath = BP . DIRECTORY_SEPARATOR;
if (!defined('DEBUG_TRACE_LOG')) {
    $logpath = $basePath . 'var' . DIRECTORY_SEPARATOR . 'log' . DIRECTORY_SEPARATOR . 'debug_trace_sql';
    if (!is_dir($logpath)) {
        mkdir($logpath, 0755, true);
    }
    define('DEBUG_TRACE_LOG', $logpath . DIRECTORY_SEPARATOR . date('ymdHis') . '.log');
    $data = [
        '_POST' => $_POST ?? null,
        '_GET' => $_GET ?? null,
        '_FILES' => $_FILES ?? null,
        '_SERVER' => $_SERVER ?? null,
        '_SESSION' => $_SESSION ?? null,
        '_input' => file_get_contents("php://input"),
        // '_stdin' => file_get_contents("php://stdin") // 这一句在命令行里会等待输入
    ];
    $msg = print_r($data, true) . '========' . PHP_EOL;
    if ($logOpen) {
        file_put_contents(
            DEBUG_TRACE_LOG,
            $msg,
            FILE_APPEND
        );
    }
}
$ignore = [ // 忽略 ObjectManager 的文件， Interceptor 的文件， Factory 的文件， Event 的文件
    'vendor' . DIRECTORY_SEPARATOR . 'magento' . DIRECTORY_SEPARATOR . 'framework' . DIRECTORY_SEPARATOR . 'Interception' . DIRECTORY_SEPARATOR . 'Interceptor.php',
    'generated',
    'vendor' . DIRECTORY_SEPARATOR . 'magento' . DIRECTORY_SEPARATOR . 'framework' . DIRECTORY_SEPARATOR . 'ObjectManager' . DIRECTORY_SEPARATOR . 'Factory',
    'vendor' . DIRECTORY_SEPARATOR . 'magento' . DIRECTORY_SEPARATOR . 'framework' . DIRECTORY_SEPARATOR . 'ObjectManager' . DIRECTORY_SEPARATOR . 'ObjectManager.php',
    'vendor' . DIRECTORY_SEPARATOR . 'magento' . DIRECTORY_SEPARATOR . 'framework' . DIRECTORY_SEPARATOR . 'Event' . DIRECTORY_SEPARATOR . 'Manager.php',
    'vendor' . DIRECTORY_SEPARATOR . 'magento' . DIRECTORY_SEPARATOR . 'framework' . DIRECTORY_SEPARATOR . 'Event' . DIRECTORY_SEPARATOR . 'Invoker' . DIRECTORY_SEPARATOR . 'InvokerDefault.php',
    'vendor' . DIRECTORY_SEPARATOR . 'magento' . DIRECTORY_SEPARATOR . 'module-staging' . DIRECTORY_SEPARATOR . 'Model' . DIRECTORY_SEPARATOR . 'Event' . DIRECTORY_SEPARATOR . 'Manager.php',
];
$pattern = array_map(function($item) use ($basePath) {
    return '(' . preg_quote($basePath . $item, '/') . ')';
}, $ignore);
$pattern = '/' . implode('|', $pattern) . '/im';
$max = 200;
$traceRecord = [];
// $traceRecord[] = __FILE__ . ':' . __LINE__;
for ($i = 0, $len = count($trace); $i < $max && $i < $len; $i++) {
    if (isset($trace[$i]['file'])) {
        if (!preg_match($pattern, $trace[$i]['file'])) {
            $file = $trace[$i]['file'];
            $line = $trace[$i]['line'] ?? '1';
            $class = $trace[$i]['class'] ?? '';
            $func = $trace[$i]['function'] ?? '';
            $record = $file . ':' . $line . ' ' . $class . ' ' . $func;
            $traceRecord[] = $record;
        }
    }
}
$msg = print_r([
    $sql,
    count($bind) < 1 ? null : $bind,
    $traceRecord,
], true) . '========' . PHP_EOL;
if ($logOpen) {
    $filer = [ // 通过正则表达式只记录某些语句
        // '`customer_entity`',
        // '`customer_address_entity`',
        // '`quote_address`',
        // '`salesrule`',
        // '`salesrule_coupon`',
        // '`salesrule_customer`',
        // '^SELECT'
        // 'customer_is_guest',
    ];
    $regexp = '';
    if (is_array($filer) && count($filer) > 0) {
        $filer = implode('|', $filer);
        $regexp = '/' . $filer . '/';
    }
    if (empty($regexp) || filter_var($sql, FILTER_VALIDATE_REGEXP, array("options" => array("regexp" => $regexp)))) {
        file_put_contents(
            DEBUG_TRACE_LOG,
            $msg,
            FILE_APPEND
        );
    }
}
# endregion logsql
```

这一段是硬写在这个方法里的，也可以硬写到其它方法里
```
vendor\magento\zendframework1\library\Zend\Db\Adapter\Abstract.php query
```

### 使用 Debug 类来输出调用栈

lib\internal\Magento\Framework\Debug.php
```php
/**
 * Prints or returns a backtrace
 *
 * @param bool $return      return or print
 * @param bool $html        output in HTML format
 * @param bool $withArgs    add short arguments of methods
 * @return string|bool
 */
public static function backtrace($return = false, $html = true, $withArgs = true)
```

可以像这样调用
```php
\Magento\Framework\Debug::backtrace();
\Magento\Framework\Debug::backtrace(false, false, false);
echo \Magento\Framework\Debug::backtrace(true, false, false);
```

### Profiler

启用
```
php bin/magento dev:profiler:enable
php bin/magento dev:profiler:enable html
php bin/magento dev:profiler:enable csvfile
```

运行 enbale 命令后会新建一个 /var/profiler 文件

不是在单元测试的情况下， cli 不会有 Profiler
启用 Profiler 的代码在
```
app/bootstrap.php
```

`app/bootstrap.php` 会通过 `$_SERVER['MAGE_PROFILER']` 或 `/var/profiler`
判断是否启用 Profiler
除此之外还会判断 http 头中的 accept 是否包含 text/html ， 只有 text/html 才会启用 Profiler

Profiler 的输出格式有两种类型 html 和 csv

如果是通过命令行设置 `/var/profiler` 的内容是 html 或 csvfile

如果是通过 `$_SERVER['MAGE_PROFILER']` 设置，MAGE_PROFILER 的值是 html 或 csvfile

如果类型是 csvfile ， profiler 的数据会保存在 `/var/log/profiler.csv` ，每次请求都会覆盖

如果类型是 html ，会直接输出在网页的最后面

csv 的每列的含义
```
id 运行时间 平均运行时间 运行次数 分配的内存 实际使用的内存
```

在 cli 中强行启用 profiler
加上这样一段
```php

\Magento\Framework\Profiler::applyConfig('html', BP, false);

\Magento\Framework\Profiler::applyConfig('csvfile', BP, false);

\Magento\Framework\Profiler::add(new \Magento\Framework\Profiler\Driver\Standard(
    [
        'outputs' => [
            'Html' => [
                'type' => \Magento\Framework\Profiler\Driver\Standard\Output\Html::class,
                'baseDir' => __DIR__,
            ]
        ]
    ]
));

\Magento\Framework\Profiler::add(new \Magento\Framework\Profiler\Driver\Standard(
    [
        'outputs' => [
            'Csvfile' => [
                'type' => \Magento\Framework\Profiler\Driver\Standard\Output\Csvfile::class,
                'baseDir' => __DIR__,
            ]
        ]
    ]
));
```

`$_SERVER['MAGE_PROFILER']` 或 `/var/profiler` 的内容可以改成这样，实现更细致的配置
```json
{
    "drivers": [
        {
            "output": "html"
        }
    ]
}

{
    "drivers": [
        {
            "outputs": ["html", "csvfile"]
        }
    ]
}

{
    "drivers": [
        {
            "outputs": [
                {
                    "type": "Magento\\Framework\\Profiler\\Driver\\Standard\\Output\\Html",
                    "baseDir": "D:\\code\\magento2\\branch-name"
                },
                {
                    "type": "Magento\\Framework\\Profiler\\Driver\\Standard\\Output\\Csvfile",
                    "baseDir": "D:\\code\\magento2\\branch-name",
                    "filePath": "/var/profilter.csv"
                }
            ]
        }
    ]
}
```

加在 `bin/magento` 的 `$application->run()` 前面
或
加在其它脚本文件的 `\Magento\Framework\App\Bootstrap::create` 后面

禁用
```
php bin/magento dev:profiler:disable
或
rm /var/profiler
```

其实只要重写 driver 就能记录每个请求的 profiler 了吧？
```
\Magento\Framework\Profiler\Driver\Standard\Output\Html::class
\Magento\Framework\Profiler\Driver\Standard\Output\Csvfile::class
```

文档
https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/setup/mage-profiler

### 文件搜索

通过正则表达式搜索某个接口的实现类或某个对象的继承类
```
implements(?:.*)ObjectManagerInterface\n
extends(?:.*)AbstractResource\n
```

搜索时的排除选项
```
.js,.css,.md,.txt,.json,.csv,.html,.less,.phtml,**/tests,**/test,**/Test,**/setup,**/view,**/magento2-functional-testing-framework,.wsdl,**/module-signifyd,**/Block,pub,generated,var,dev
```

```
app/code/Vendor/**/*.php
app/**/*Test.php
magento/**/*.php
```

### 通过命令行运行一些测试的代码

修改这个文件的 execute 方法，用 exit(0); 来结束
```
vendor/magento/module-indexer/Console/Command/IndexerInfoCommand.php
```

例子
```php
    protected function execute(InputInterface $input, OutputInterface $output)
    {
        $objectManager = \Magento\Framework\App\ObjectManager::getInstance();

        /** @var \Magento\Framework\App\State */
        $appState = $objectManager->get(\Magento\Framework\App\State::class);
        try { // 没有这句很容易会出现 Area code is not set 的错误
            $appState->setAreaCode(\Magento\Framework\App\Area::AREA_ADMINHTML);
        } catch (\Exception $e) {
        }

        // 可以尝试这样更改 store view
        // /** @var \Magento\Store\Model\StoreManagerInterface */
        // $storeManager =  $objectManager->get(\Magento\Store\Model\StoreManagerInterface::class);
        // $storeManager->setCurrentStore('zh_Hans_CN');

        /** @var \Magento\Framework\App\ResourceConnection */
        $connection = $objectManager->get(\Magento\Framework\App\ResourceConnection::class);
        $conn = $connection->getConnection();

        /** @var \Mageplaza\SocialLogin\Model\Social */
        $social = $objectManager->get(\Mageplaza\SocialLogin\Model\Social::class);
        $customer = $social->getCustomerByEmail('qwe@asd.com');

        /** @var \Magento\Quote\Model\QuoteFactory */
        $quoteFactory = $objectManager->get(\Magento\Quote\Model\QuoteFactory::class);
        $quote = $quoteFactory->create();
        $quote->setCustomer($customer->getDataModel());
        $address = $quote->getShippingAddress();
        var_dump($address->getCity());

        exit(0);

        $indexers = $this->getAllIndexers();
        foreach ($indexers as $indexer) {
            $output->writeln(sprintf('%-40s %s', $indexer->getId(), $indexer->getTitle()));
        }
    }
```

运行命令
```
php bin/magento indexer:info
php -d xdebug.remote_autostart=on bin/magento indexer:info
php -d xdebug.start_with_request=yes bin/magento indexer:info
```

通过命令行运行测试代码，可以不加载前端资源，反馈的速度更快。
修改原本的命令行是为了不运行构建的命令就能生效。
一些对象可以通过 \Magento\Framework\App\ObjectManager::getInstance()->get() 的方法获得。
indexer:status 的输出就包含了 indexer:info 的输出。

直接运行测试代码，要在项目的根目录里运行，但这种方式无法调试，这种运行方式很容易忽略一些模块的 plugin 或 event
```bash
php -a <<- 'EOF'
try {
// 引入 magento2 的引导文件
require __DIR__ . '/app/bootstrap.php';
// 创建一个应用对象
$bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
// 获取一个对象管理器
$objectManager = $bootstrap->getObjectManager();

// 如果出现这种错误 area code is not set ，则加上这两句， area 的值可以根据实际场景修改
$areaCode = \Magento\Framework\App\Area::AREA_FRONTEND;
$objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
$objectManager->configure(
    $objectManager
        ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
        ->load($areaCode)
);

// 获取一个文件系统对象
$fileSystem = $objectManager->get(\Magento\Framework\Filesystem::class);
// 获取临时目录的路径
$tempDir = $fileSystem->getDirectoryRead(\Magento\Framework\App\Filesystem\DirectoryList::TMP)->getAbsolutePath();
// 输出路径
echo $tempDir;
} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
EOF
```

```php
try {
// 引入 magento2 的引导文件
require __DIR__ . '/app/bootstrap.php';
// 创建一个应用对象
$application = new \Magento\Framework\Console\Cli('Magento CLI');
// 获取一个对象管理器
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();

$areaCode = \Magento\Framework\App\Area::AREA_CRONTAB;
$objectManager->get(\Magento\Framework\App\State::class)->setAreaCode($areaCode);
$objectManager->configure(
    $objectManager
        ->get(\Magento\Framework\App\ObjectManager\ConfigLoader::class)
        ->load($areaCode)
);

// 获取一个文件系统对象
$fileSystem = $objectManager->get(\Magento\Framework\Filesystem::class);
// 获取临时目录的路径
$tempDir = $fileSystem->getDirectoryRead(\Magento\Framework\App\Filesystem\DirectoryList::TMP)->getAbsolutePath();
// 输出路径
echo $tempDir;
} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
```

```php
try {
// 引入 magento2 的引导文件
require __DIR__ . '/app/bootstrap.php';
// 创建一个应用对象
$application = new \Magento\Framework\Console\Cli('Magento CLI');
// 获取一个对象管理器
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
// 这两句主要用在 git for windows 的环境下，主要用在 php -a
putenv('COLUMNS=80');
putenv('LINES=50');
// 允许执行多个命令，不然会只执行一个命令然后直接 exit
$application->setAutoExit(false);

$command = 'magento indexer:status catalogrule_product';
$application->run(new \Symfony\Component\Console\Input\ArgvInput(explode(' ', $command)));

$command = 'magento indexer:status catalog_product_price';
$application->run(new \Symfony\Component\Console\Input\ArgvInput(explode(' ', $command)));

} catch (\Throwable $e) {
    echo join(PHP_EOL, [
        $e->getFile() . ':' . $e->getLine(),
        $e->getMessage(),
        $e->getTraceAsString(),
    ]);
}
```

### 前端的调试

- 可以这样在浏览器查看前端模块的数据
    ```js
    require('Magento_Checkout/js/model/quote');
    ```

- 通过浏览器的断点来实现前端的调试
- 一些情况下可以使用使用鼠标点击的事件作为断点，如果是火狐浏览器可以直接查看节点绑定的事件
- 忽略一些 js 文件，把这些 js 文件标记为库文件
- 使用浏览器的覆盖功能，直接在前端修改 js 和 css 代码，这样做的好处是不用运行 setup:static-content:deploy 这种命令

### 修改后台的帐号密码

笔者在二次开发 magento2 的过程中，登录后台时总是失败， magento2 似乎有一套很 ~~混乱~~ 很 ~~复杂~~ 的规则来限制后台的登录。

这里记录一下通过修改数据库里对应的表来完成登录。
~~这些记录可能会随着magento的更新而失效~~

和后台登录相关的表
```
admin_passwords
admin_user
admin_user_expiration
```

顺利登录时各个字段的状态
- admin_user
    - is_active 设为 1
    - failures_num 设为 0
    - lock_expires 设为 小于当前的时间，至少是 2 天前，避免受到时区的影响 `date_add(now(), interval -2 day)`
    - first_failure 设为 NULL
- admin_passwords
    - last_updated 设为当前的时间
    - expires 设为 0
- admin_user_expiration
    - 这个表里不能有对应的记录
- 这两个字段的值需要一致
   - admin_user.password
   - admin_passwords.password_hash

用于观察的 sql
```sql
select
	admin_user.user_id,
	admin_user.firstname,
	admin_user.lastname,
	admin_user.email,
	admin_user.username,
	admin_user.is_active,
	admin_user.lognum,
	admin_user.failures_num,
	admin_user.first_failure,
	admin_user.lock_expires,
	admin_user.password,
	admin_passwords.password_id,
	admin_passwords.password_hash,
	admin_passwords.expires,
	FROM_UNIXTIME(admin_passwords.expires),
	admin_passwords.last_updated,
	FROM_UNIXTIME(admin_passwords.last_updated)
from admin_user
left join admin_passwords on admin_user.user_id = admin_passwords.user_id
WHERE admin_user.email = 'admin@example.com'
order by admin_passwords.password_id desc limit 1;
```

用于更新的 sql
```sql
-- 更新 admin_user
UPDATE admin_user
SET
	is_active=1,
	failures_num=0,
	first_failure=NULL,
	-- lock_expires=NULL,
	lock_expires=date_add(now(), interval -3 day),
	modified=current_timestamp()
where admin_user.email = 'admin@example.com';

-- 更新 admin_passwords
UPDATE admin_passwords
SET
	expires=0,
	last_updated=unix_timestamp(now())
where password_id = (
	select * from (
		select password_id
		from admin_passwords
		left join admin_user on admin_user.user_id = admin_passwords.user_id
		where admin_user.email = 'admin@example.com'
		order by admin_passwords.password_id desc
		limit 1
	) as t
);

-- 删除 admin_user_expiration 里对应的记录
DELETE FROM admin_user_expiration
WHERE user_id = (
    select user_id
    from admin_user
    where email = 'admin@example.com'
    limit 1
);
```

生成新的密码
```php
// 直接生成一个密码，在命令行里是用，只运行一次，因为重置了key，可能会使其他逻辑混乱
// 输出的值，填到 admin_user.password 和 admin_passwords.password_hash
/** @var \Magento\Framework\App\ObjectManager */
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
/** @var \Magento\Framework\Encryption\Encryptor */
$encryptor = $objectManager->get(\Magento\Framework\Encryption\Encryptor::class);
/** @var \Magento\Framework\App\DeploymentConfig */
$deploymentConfig = $objectManager->get(\Magento\Framework\App\DeploymentConfig::class);
$cryptkey = preg_split('/\s+/s', trim((string)$deploymentConfig->get('crypt/key')))[0]; // 本地的 key
$cryptkey = '4oyi2yvpl8kx3sh9e4u05vnql41kn8fa'; // crypt/key ，其它的 key ，可能会在本地生成用于线上环境的 password
$encryptor->setNewKey($cryptkey);
$password = 'password#12345678'; // 新的密码
echo $encryptor->getHash($password, true, $encryptor::HASH_VERSION_ARGON2ID13_AGNOSTIC);
exit(0);
```

通过命令行新建管理员
```
php bin/magento admin:user:create --admin-user="360magento" --admin-password="Admin@123" --admin-email="admin@360magento.com" --admin-firstname="MyFirstName" --admin-lastname="MyLastName"
```

分配角色给刚刚新建的用户
```sql
INSERT INTO magento_preprod.authorization_role
(parent_id,tree_level,sort_order,role_type,user_id,user_type,role_name,gws_is_all,gws_websites,gws_store_groups)
select
    1,2,0,'U',user_id,'2',username,1,NULL,NULL
from admin_user
where admin_user.username = '360magento';
```

通过在数据库里插入记录来新建管理员
```
其实就是在这三表表插入对应的记录
admin_user
admin_passwords
authorization_role
```

在后台新建客户(customer)

和权限相关的表
```
authorization_role
authorization_rule
```

### sales_order 表的两个状态
- state 是 magento 内部的状态
    - 写死在文件
    - vendor\magento\module-sales\Model\Order.php
- status 可以是二次开发时自定义的状态
    - 写在数据库里的表
    - vendor\magento\module-sales\Model\ResourceModel\Order\Status.php
    - sales_order_status
- status 和 state 的对应关系在这个表里 sales_order_status_state

<!--
select * from sales_order_status;
select * from sales_order_status_state;
-->

### 打补丁
- 遇到问题，可以先搜索一下 github 的 iusses ，同样的问题可能已经出了补丁，不用自己修改。
- 可以在这个站点里找到对应的补丁
    - https://devdocs.magento.com/quality-patches/tool.html
- 关于 Quality Patches Tool (QPT) 工具的使用
    - https://devdocs.magento.com/quality-patches/usage.html
    - https://support.magento.com/hc/en-us/articles/360047125252
    - https://support.magento.com/hc/en-us/articles/360047139492
- 也可以把下载的 patch 文件单独复制出来，然后用 cweagans/composer-patches 打补丁
<!-- acsd mdva 补丁的前缀其实是什么的缩写？ -->

### 单元测试

从文档里看至少有三种命令可以运行测试
```
直接用 phpunit 运行测试
php ./vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist
用 magento 的命令运行测试
php bin/magento dev:tests:run
用 mftf 运行测试
php ./vendor/bin/mftf run
```

magento2 也支持使用 codecept 测试，只是不推荐
https://developer.adobe.com/commerce/testing/functional-testing-framework/commands/codeception/

MFTF(Magento Functional Testing Framework, Magento 功能 测试 框架)
MFTF 一般是要单独安装的，
MFTF 是一个类似于 codecept 的测试框架，但只能用在 magento2

magento2 似乎有一套很完善很复杂的测试
https://developer.adobe.com/commerce/testing/


单独地运行一个测试用例
```
php vendor/phpunit/phpunit/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Magento/Indexer/Test/Unit/Model/IndexerTest.php
php -d xdebug.remote_autostart=on vendor/phpunit/phpunit/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Magento/Indexer/Test/Unit/Model/IndexerTest.php
composer exec -v -- phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Magento/Indexer/Test/Unit/Model/IndexerTest.php
```

<!--
ITF (Integration testing framework, 集成测试框架) 
./vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist

php -f vendor/bin/phpunit -- -c dev/tests/unit/phpunit.xml.dist
php bin/magento dev:test:run static
    all, unit, integration, integration-all, static, static-all, integrity, legacy, default
-->

### 从 marketplace.magento.com 下载和安装拓展
1. 登录
1. 购买
1. 获取包名和版本
1. 修改 composer.json 加上 仓库地址和帐号密码
1. 运行 composer require
1. 修改 app/etc/config.php
1. 运行 bin/magento setup:upgrade
1. 参考 https://devdocs.magento.com/extensions/install

### 常见的 magento 扩展供应商
- magento https://commercemarketplace.adobe.com/extensions.html
- mageplaz https://www.mageplaza.com/
- magefan https://magefan.com/
- amasty https://amasty.com/
- vnecoms https://www.vnecoms.com/
- webkul https://webkul.com/
- MGT-Commerce https://www.mgt-commerce.com/

<!--
https://devdocs.magento.com/guides/v2.4/config-guide/cli/config-cli-subcommands-cron.html

https://devdocs.magento.com/guides/v2.4/config-guide/cron/custom-cron.html
-->

### 备份源码和数据库

magento2 有备份功能，但已经弃用
https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/tutorials/backup

- 备份源码
    - 在 composer.json 里加上这一段
    ```
    "archive": {
        "exclude": ["var", "generated", "pub/static", ".git", ".vscode"]
    }
    ```
    - 然后在根目录运行这句命令
    ```
    composer archive --format=zip --file=magento2
    composer archive --format=zip --file=magento2-$(date +%Y%m%d)
    ```

<!--
tar -czvf /var/www/html/magento2.tar.gz /var/www/html/magento2
    可以用 --exclude 参数来忽略一些目录或文件，例如这样
    tar -czvf /var/www/html/magento2.tar.gz \
        --exclude=var \
        --exclude=generated \
        --exclude=pub/static \
        --exclude=.git \
        --exclude=.vscode \
        /var/www/html/magento2

git archive --format=zip --output=archiveFileName.zip HEAD
    git 会根据 .gitignore 文件的内容排除一些文件，但 .gitignore 要提交到仓库里才生效
-->

- 备份数据库
```
mysqldump -u root -p magento2 > backup_database.sql
mysqldump -u root -p magento2 --no-create-info > backup_database.sql
```

## 参考

中文文档 https://experienceleague.adobe.com/docs/commerce.html?lang=zh-Hans

github 里 magento2 的模块例子
- https://github.com/magento/magento2-samples
- sample-module-minimal 是最简单的模块例子

https://developer.adobe.com/commerce/php/architecture/

生成 magento 模块 https://cedcommerce.com/magento-2-module-creator/

https://devdocs.magento.com/guides/v2.4/extension-dev-guide/module-development.html

http://www.wps.team/book/magento2/

<!--
这是一个收费的文档
https://www.kancloud.cn/zouhongzhao/magento2-in-action


在这个位置加上 WHERE
vendor\magento\zendframework1\library\Zend\Db\Select.php
_where

Filter
vendor\magento\framework\Api\Filter.php
vendor\magento\framework\Api\AbstractSimpleObject.php

FilterGroup
vendor\magento\framework\Api\Search\FilterGroup.php
vendor\magento\framework\Api\AbstractSimpleObject.php

filter_groups -> FilterGroup的数组
FilterGroup -> \Magento\Framework\Api\Search\FilterGroup
filters -> Filter的数组
Filter ->  \Magento\Framework\Api\Search\Filter

搜索通常是使用这两种对象
SearchCriteria
Collection

搜索通常是把 Filter 转换为 sql 或 es 的 where 语句


getData 和 setData
一般的对象
vendor\magento\framework\DataObject.php
模型的对象
vendor\magento\framework\Model\AbstractModel.php

除了对应的方法还要留意构造函数
子类的方法有可能覆盖父类的方法

magento2 里用于执行单个定时任务的工具
https://github.com/netz98/n98-magerun2
安装这个工具可以直接跑某个指定的cron job
n98-magerun2.phar sys:cron:run sales_clean_quotes
其实这个工具还有很多其它功能的

curl -O https://files.magerun.net/n98-magerun2.phar && chmod +x ./n98-magerun2.phar;
su www-data -c "./n98-magerun2.phar sys:cron:run sales_clean_quotes"
这样运行 数据库里也有记录，从源码看，这是直接插入数据库的

9x 版本支持 8.1
10x版本不支持 8.1
curl -L -O https://github.com/netz98/n98-magerun2/releases/download/9.5.1/n98-magerun2.phar
curl -L -O https://github.com/netz98/n98-magerun2/releases/download/10.0.2/n98-magerun2.phar


配置文件修改后，要清除一次缓存
php bin/magento c:c



php bin/magento setup:upgrade --keep-generated

构建前端时忽略后台
php bin/magento setup:static-content:deploy -f --exclude-area=adminhtml
构建前端时忽略前台
php bin/magento setup:static-content:deploy -f --exclude-area=frontend

-j 参数 使用多进程的方式构建前台
-j 参数 windows 用不了，因为依赖了 pcntl_fork
php bin/magento setup:static-content:deploy -f -j 8 --exclude-area=frontend
php bin/magento setup:static-content:deploy -f -j 8 --exclude-area=adminhtml

只构建英语的前台
php bin/magento setup:static-content:deploy -f --area=frontend --language=en_US
只构建英语的后台
php bin/magento setup:static-content:deploy -f --area=adminhtml --language=en_US

php bin/magento setup:static-content:deploy --help 还有一些技巧

查看一个类的 Preference 和 Plugins
php bin/magento dev:di:info "Magento\CatalogImportExport\Model\Import\Product\CategoryProcessor"




magento/catalog
    后台设置位置 Catalog -> Products -> product setting -> Related Products, Up-sells, and Cross-sells
    相关的索引器
        catalogrule_rule
        catalogrule_product
magento/module-target-rule 这个不生效，应该是索引的问题
    后台设置位置 Marketing -> Related Products Rules
    相关的索引器
        targetrule_rule_product
        targetrule_product_rule
    相关的表
        magento_targetrule
        magento_targetrule_product
        magento_targetrule_customersegment
amasty/mostviewed
    后台设置位置 Catalog -> Related Product Rules
    相关的索引器
        amasty_mostviewed_rule_product
        amasty_mostviewed_product_rule

magento/catalog 是 ce 版的功能
magento/module-target-rule 是 ee 版的功能
amasty/mostviewed 是第三方的模块

magento/module-target-rule 是通过替换 block 的方式加上对应的产品
    vendor\magento\module-target-rule\view\frontend\layout\catalog_product_view.xml
amasty/mostviewed 是通过 拦截 的方式加上对应的产品
    vendor\amasty\mostviewed\etc\frontend\di.xml
        <type name="Magento\Catalog\Block\Product\ProductList\Related">
            <plugin name="Amasty_Mostviewed::collectionRelated" type="Amasty\Mostviewed\Plugin\Community\Related"/>
        </type>
        <type name="Magento\TargetRule\Block\Product\AbstractProduct">
            <plugin name="Amasty_Mostviewed::collection" type="Amasty\Mostviewed\Plugin\Enterprise\Product"/>
        </type>





AdminPortal
MARKETING
Cart Price Rules
优惠券大概就两种
    指定 code 的
    自动生成 code 的
        自动生成的优惠券是通过队列生成的
        这是运行队列的命令 php bin/magento queue:consumers:start codegeneratorProcessor

优惠券和订单相关的表
salesrule_coupon_usage
    coupon_id 对应 salesrule_coupon 的 coupon_id
    customer_id
    times_used 同一个用户消耗同一个 coupon_code 的数量
salesrule_coupon \Magento\SalesRule\Model\Coupon
    coupon_id
    rule_id 对应 sequence_salesrule 的 sequence_value
    code 这个字段就是优惠码
    usage_limit
    usage_per_customer
    times_used 同一个 coupon_code 消耗的数量
    expiration_date 到期时间
salesrule_customer \Magento\SalesRule\Model\Rule\Customer
    rule_id 对应 sequence_salesrule 的 sequence_value
    customer_id
    times_used 同一个用户消耗同一个 rule 的数量
sequence_salesrule 这是一个奇怪的表，应该和队列有关
    sequence_value
salesrule 这个表的值对应 Cart Price Rules 页面的值
    row_id 这个是主键，这个是版本
    rule_id 对应 sequence_salesrule 的 sequence_value
    name
    times_used 只要 rule 的 coupon_code 有消耗就会加1
    uses_per_customer
    uses_per_coupon
    conditions_serialized 生效的条件，这是一个 json 字符串
amasty_amrules_usage_limit
    salesrule_id 对应 salesrule 的 row_id
    limit 全局的数量限制？
sales_order
    coupon_code 对应 salesrule_coupon 的 code
    coupon_rule_name 对应 salesrule 的 name
    applied_rule_ids 这个订单应用了哪些 rule
quote
    coupon_code 对应 salesrule_coupon 的 code
    applied_rule_ids 这个购物车应用了哪些 rule

applied_rule_ids 是一个字符串
多个值用逗号开个，单个值就是 salesrule 里的 rule_id

这个是对应的索引器
salesrule_rule

salesrule salesrule_coupon 一对多
salesrule_coupon salesrule_coupon_usage 一对多
salesrule salesrule_customer 一对多


check per coupon usage limit
salesrule_coupon
    salesrule_coupon.usage_limit 存在 且 salesrule_coupon.times_used 大于等于 salesrule_coupon.usage_limit 返回 flase
    salesrule_coupon_usage.times_used 大于等于 salesrule_coupon.usage_per_customer 返回 flase

check per rule usage limit
salesrule
    salesrule_customer.times_used 大于等于 salesrule.uses_per_customer 返回 false


coupon_code 是否达到了数量上限
这个用户使用了同一个 coupon_code 多少次
这个用户使用了同一个 rule 多少次


在购物车使用了，不会更新优惠券的表
好像多个用户使用同一优惠券加入购物车都不会有影响

多个用户使用同一优惠券加入购物车
其中一个用户先结算
如果优惠券有数量限制，那么另一个会自动失效，但没有提示


coupon 新建界面里的
    Uses per Coupon
    Uses per Customer
对应的是
    salesrule
        uses_per_coupon
        uses_per_customer
    salesrule_coupon
        usage_limit
        usage_per_customer
coupon 新建界面里的
     Global Uses Limit
对应的是
    amasty_amrules_usage_limit
        limit


select
    row_id,
    rule_id,
    name,
    description,
    conditions_serialized
from salesrule where rule_id = 5898;

可以通过 conditions_serialized 字段查看 rule 生效的代码


关键对象 和 相关的表

客户 customer_entity
    customer_id
    username
    email
产品 catalog_product_entity
    product_id
    产品的状态
        status
        visibility
        approval
        这几个值都在 catalog_product_entity_int
            select @attr_product_status:=attribute_id from eav_attribute where attribute_code = 'status' and backend_type = 'int';
            select @attr_approval:=attribute_id from eav_attribute where attribute_code = 'approval' and backend_type = 'int';
            select @attr_visibility:=attribute_id from eav_attribute where attribute_code = 'visibility' and backend_type = 'int';
    产品的库存
        cataloginventory_stock vendor\magento\module-catalog-inventory\Model\ResourceModel\Stock.php
            定义“仓库/库存池”
            如果没有启用 msi ，就只会有一个默认仓库
                SELECT * FROM cataloginventory_stock;
                +----------+------------+------------+
                | stock_id | website_id | stock_name |
                +----------+------------+------------+
                |        1 |          0 | Default    |
                +----------+------------+------------+
        cataloginventory_stock_item vendor\magento\module-catalog-inventory\Model\ResourceModel\Stock\Item.php
            数据主表
            仓库中每个产品的库存数据
            is_in_stock
            qty
            manage_stock
            use_config_manage_stock
        cataloginventory_stock_status vendor\magento\module-catalog-inventory\Model\ResourceModel\Stock\Status.php
            索引表
                刷新 cataloginventory_stock 索引就能更新了
                主要供前端（如产品列表、详情页）、API或搜索索引快速判断产品“可售”（salable）状态
                单向同步，数据流从 cataloginventory_stock_item 指向 cataloginventory_stock_status
            stock_status
            qty
        eav 里也有一个和库存相关的值 quantity_and_stock_status
            这个值在 catalog_product_entity_int
            select @attr_quantity_and_stock_status:=attribute_id from eav_attribute where attribute_code = 'quantity_and_stock_status' and backend_type = 'int';
            但似乎已经弃用了
        MSI (Multi-Source Inventory) 多源库存
购物车 quote
    购物车id quote.entity_id
    customer_id
    相关的表
        quote
        quote_item
        quote_item_option
        quote_address
        quote_shipping_rate
        union_shipping_quote_item
订单 sales_order
    order_id
    customer_id
    increment_id
    相关的表
        sales_order
        sales_order_item
        sales_order_status
        sales_order_status_history
        sales_order_payment
        sales_order_address
        sales_creditmemo
        sales_creditmemo_comment
        sales_order_tax
        sales_invoice
        sales_invoice_comment
        sales_shipment
        sales_shipment_item
        sales_shipment_comment
        sales_shipment_track
订单的送货 sales_shipment
订单的备忘录 sales_creditmemo
订单的发票 sales_invoice
地址
    customer_address_entity
    quote_address
    quote_address_item
    sales_order_address
    service_center_address
    union_shipping_oto_store
分类 catalog_category_entity
管理员 admin_user
支付方式 sales_order_payment
销售规则 salesrule
配置 core_config_data
还有一些 _grid 结尾的表


eav 模型里还有一些表无法理解？
    **_eav_attribute 例如 customer_eav_attribute catalog_eav_attribute
    eav_attribute_group
    eav_attribute_label
        用于实现属性名称的多语言/多店铺视图 (Store View) 翻译。
        eav_attribute 表中有一个默认的 frontend_label（前台标签）。
        如果某个属性在特定的 Store View（例如法语店或中文店）需要显示不同的名称，系统就会在 eav_attribute_label 表中添加一条记录，以覆盖默认标签。
    eav_attribute_option
    eav_attribute_option_value 一些情况下 eav 里具体的值好像是存在这个表里的
    eav_attribute_set
    eav_entity_attribute

catalog_product_index* 之一类表是用在 索引 catalog_product_attribute

SHOW TABLES LIKE '%eav%';
SHOW TABLES LIKE '%_entity';

+-------------------------------------------+
| Tables_in_magento (%eav%)                 |
+-------------------------------------------+
| catalog_eav_attribute                     |
| catalog_product_index_eav                 |
| catalog_product_index_eav_decimal         |
| catalog_product_index_eav_decimal_idx     |
| catalog_product_index_eav_decimal_replica |
| catalog_product_index_eav_decimal_tmp     |
| catalog_product_index_eav_idx             |
| catalog_product_index_eav_replica         |
| catalog_product_index_eav_tmp             |
| customer_eav_attribute                    |
| customer_eav_attribute_website            |
| eav_attribute                             |
| eav_attribute_group                       |
| eav_attribute_label                       |
| eav_attribute_option                      |
| eav_attribute_option_value                |
| eav_attribute_set                         |
| eav_entity                                |
| eav_entity_attribute                      |
| eav_entity_datetime                       |
| eav_entity_decimal                        |
| eav_entity_int                            |
| eav_entity_store                          |
| eav_entity_text                           |
| eav_entity_type                           |
| eav_entity_varchar                        |
| eav_form_element                          |
| eav_form_fieldset                         |
| eav_form_fieldset_label                   |
| eav_form_type                             |
| eav_form_type_entity                      |
+-------------------------------------------+


sales_order 和金额相关的字段
小结 subtotal
税 tax
运费 shipping
折扣 discount
实际支付的金额 total_paid
订单的总金额 grand_total

base_subtotal 基础货币的 小结 不 包含 税 运费 折扣
base_grand_total 基础货币的 最终金额 包含 小结 税 运费 折扣

有 base_ 前缀的就是 基础货币
没有 base_ 前缀的就是 订单货币

有 _incl_tax 后缀的就是 包含税
没有 _incl_tax 后缀的就是 不包含税
这种后缀 一般用在 运费 和 小结 里

带有 compensation 的应该都是 补偿 相关的字段

基础货币（Base Currency）
全球货币（Global Currency）
订单货币（Order Currency）

区分得这么详细是为了处理国际订单和更好地生成财务报表

total_due
base_to_global_rate
base_to_order_rate


magento2的布局有两种类型
1. 页面布局(page layout) -> 在 page_layout 目录里的 xml 文件
2. 页面配置(page configuration) -> 在 layout 目录里的 xml 文件

页面布局 的 xml 只包含 容器
页面配置 的 文件名 就是 布局id

绝大多数情况下修改的是 页面配置 文件

这个就是 magento2 最基础的布局
vendor\magento\module-theme\view\base\page_layout\empty.xml
更完整的代码可以参考这个目录下的文件
vendor\magento\module-theme\view\base



// magento2 的事务
/** @var \Magento\Framework\App\ResourceConnection */
$resourceConnection = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Framework\App\ResourceConnection::class);
$connection = $resourceConnection->getConnection();
$connection->beginTransaction();
try {
    // 一些数据库修改的操作
    $connection->commit();
} catch (\Exception $e) {
    $connection->rollBack();
    throw $e;
}


$timeZone = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Framework\Stdlib\DateTime\TimezoneInterface::class);
$currentTimezone = @date_default_timezone_get();
@date_default_timezone_set($timeZone->getConfigTimezone());
$strtime = strtotime($strtime);
@date_default_timezone_set($currentTimezone);

strtotime 的会使用 系统时区 转换 时间戳
使用 date_default_timezone_set 设置系统时区
使用 date_default_timezone_get 获取系统时区

这是获取当前时区
$timeZone = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Framework\Stdlib\DateTime\TimezoneInterface::class);
$timeZone->getConfigTimezone();

这是获取默认时区，代码里写死是 utc 的
$timeZone = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Framework\Stdlib\DateTime\TimezoneInterface::class);
$timeZone->getDefaultTimezone();

时间戳 -> 格式化字符串
    (new \DateTime())
        ->setTimezone(new \DateTimeZone($this->timezone->getConfigTimezone()))
        ->setTimestamp(1785560215)->format('Y-m-d H:i:s')
格式化字符串 -> 时间戳
    var_dump((new \DateTime('2026-08-01 12:56:55', new \DateTimeZone('UTC')))->getTimestamp());
一种格式 -> 另一种格式
    var_dump((new \DateTime('2026-08-01 12:56:55', new \DateTimeZone('UTC')))->format('Y-m-d H:i:s'));
一种格式 -> 转换时区后
    var_dump((new \DateTime('2026-08-01 12:56:55', new \DateTimeZone($this->timezone->getConfigTimezone())))->format('Y-m-d H:i:s'));

保存在数据库里的时间
    如果是时间戳就不用考虑时区
    如果是格式化的字符串
        先看看有没有包含时区
        如果没有包含时区
            要判断保存时是以什么时区保存的
                其中 product eav 的 datetime 是以 utc 时区保存的

关键这两个php类
IntlDateFormatter
DateTime

在这个位置，也把时区设为 utc
app\bootstrap.php

在这个位置里，连接完数据库后，时区会马上设置为 utc
vendor\magento\framework\DB\Adapter\Pdo\Mysql.php
_connect


在 magento2 里，一些位置能自动完成时区的转换，一些位置还是需要手动来转换
数据库里的类型
    int string date datetime time
需要显示的格式
    时间戳 格式化的字符串
格式化的字符串
    $fmt = new \IntlDateFormatter($storeCode);
    $fmt->setTimeZone($timezone);
    $fmt->setPattern('yyyy年 M月 dd日, hh:mm a');
    return $fmt->format($timestamp);
    https://www.php.net/manual/en/class.intldateformatter.php
    https://unicode-org.github.io/icu/userguide/format_parse/datetime/


magento2 的时区保存在core_config_data表的这个位置 general/locale/timezone
select * from core_config_data where path like '%timezone%'

在php的代码里这样获取
$timezone = \Magento\Framework\App\ObjectManager::getInstance()->get(\Magento\Framework\Stdlib\DateTime\TimezoneInterface::class);
var_dump($timezone->getConfigTimezone());

在后台里这样设置
Stores -> Configuration -> General -> General -> Locale Options


Magento2 有三种运行模式，按性能由低到高，
依次为：developer < default < production

magento2 有三种运行模式，分别是：
developer：这是开发者模式，适合开发和调试 magento2 应用。在这个模式下，错误信息和日志会更详细，静态文件不会缓存，代码修改会立即生效。
default：这是默认模式，适合一般的使用场景。在这个模式下，错误信息和日志会比较简洁，静态文件会缓存，代码修改需要重新部署才能生效。
production：这是生产模式，适合正式的运营环境。在这个模式下，错误信息和日志会最少，静态文件会压缩和合并，代码修改需要重新编译和部署才能生效。
你可以使用以下命令来查看或设置 magento2 的运行模式：
bin/magento deploy:mode:show：查看当前的运行模式
bin/magento deploy:mode:set {mode}：设置运行模式为 developer, default 或 production
bin/magento deploy:mode:set production --skip-compilation：设置运行模式为 production 但跳过编译步骤

是 app/etc/env.php 里的这个值
    'MAGE_MODE' => 'developer',

magento2 的维护模式
php bin/magento maintenance:enable
php bin/magento maintenance:disable
php bin/magento maintenance:status

magneto2 的维护模式是用在生产环境里的，

magento2 查看当前开发模式
php bin/magento deploy:mode:show
magento2 把开发模式切换成 开发者模式
php bin/magento deploy:mode:set developer

magento2 安装示例数据，安装示例数据需要切换到开发者模式
php bin/magento sampledata:deploy
php bin/magento setup:upgrade


magento2 是如何加载对象的？
Plugins 是如何实现的？
preference 是如何实现的？
Events 是如何实现的？

有没有什么办法可以手动更新 generated 里的文件？



一个 界面 的显示是被哪些数据所影响的？
数据
    赋值在哪里
    保存在哪里
    显示在哪里
    从获取到显示之间经过了哪些位置？


magento2 是如何加载对象的？
    这个要先了解 composer 是如何自动加载对象的
        spl_autoload_register
        这个要先了解 原生的php 是如何加载对象的
            include include_once
            require require_once
            命名空间
    几乎所有的类都是通过 \Magento\Framework\App\ObjectManager 的 create 方法创建的
    create 方法 之后才是 composer 的 loadClass 方法
        \Magento\Framework\App\ObjectManager create ->
        \Magento\Framework\ObjectManager\ObjectManager create ->
        \Magento\Framework\ObjectManager\Factory\AbstractFactory createObject

    模块下的这几个文件是什么时候加载的？
        etc/module.xml
        composer.json 这个是给 composer 用的，只有 composer 的命令会用到
        registration.php 也是通过 composer 的文件来加载的
            根目录下的 composer.json 里有声明
            引用这个文件 app/etc/NonComposerComponentRegistration.php
            NonComposerComponentRegistration.php 会加载全部模块下的 registration.php
            其实 registration.php 也只是运行一次 \Magento\Framework\Component\ComponentRegistrar::register


magento2 是如何读取配置的？
    没有缓存的
    有缓存的

    配置文件是通过这里读取的
    \Magento\Framework\Config\FileResolverInterface
    \Magento\Framework\Config\FileResolver
    获取配置文件路径
    vendor\magento\framework\Module\Dir\Reader.php
    读取配置文件内容
    vendor\magento\framework\Filesystem\File\Read.php

    这个是用于读取配置的
    \Magento\Framework\App\Config\ScopeConfigInterface \Magento\Framework\App\Config
        \Magento\Framework\App\Config\ScopeCodeResolver
        \Magento\Framework\App\Config\ConfigTypeInterface
            \Magento\Framework\App\Config\ConfigSourceInterface Magento\Config\App\Config\Type\System
                \Magento\Config\App\Config\Type\System\Reader
                    \Magento\Framework\App\Config\ConfigSourceInterface 这个接口似乎有很多实现的类
    这个是用于修改配置的，主要是针对数据库的 core_config_data 表
    \Magento\Config\Model\Config

    后台配置页的Controller
    vendor\magento\module-config\Controller\Adminhtml\System\Config\Edit.php

    最早的配置是在 \Magento\Framework\App\ObjectManagerFactory create 里读取的
    在这个方法中 \Magento\Framework\App\ObjectManagerFactory create
        会创建一个新的 ObjectManager 对象，
            会传入 \Magento\Framework\ObjectManager\FactoryInterface 对象，
            最早的 di 文件，
            最早的 $sharedInstances 这些对象是写死在代码里的



入口文件
    require __DIR__ . '/app/bootstrap.php';
        require_once __DIR__ . '/autoload.php'; // 在这个位置加载 composer
            ./vendor/autoload.php
    // 创建一个 Bootstrap 对象
    $bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER);
    // 创建一个 Application 对象
    $app = $bootstrap->createApplication(\Magento\Framework\App\Http::class);
        // Application 对象 也是通过 objectManager 对象创建的
        // $application = $this->objectManager->create($type, $arguments);
    // 通过 Bootstrap 对象 运行 Application 对象
    $bootstrap->run($app);
        // 这两句是关键
        $response = $application->launch(); // 处理请求
        $response->sendResponse(); // 输出响应

vendor\magento\framework\App\Http.php launch
    vendor\magento\framework\App\FrontController.php dispatch
        vendor/magento/framework/App/Router/DefaultRouter.php match // 匹配路由
        processRequest // 处理请求
            vendor\magento\framework\App\Request\ValidatorInterface.php validate // 判断请求是否合法
            getActionResponse // 处理请求
                执行 $actionInstance->dispatch($request); 或 $actionInstance->execute();
                $actionInstance 就是具体的控制器对象了
                从这里返回的就是 result 了
    renderResult


magento2 的命令行是通过 
\Magento\Framework\Console\Cli 继承 \Symfony\Component\Console\Application
后，直接调用 \Symfony\Component\Console\Application doRun 实现的
所以 magento2 的核心其实是
\Magento\Framework\App\Bootstrap
\Magento\Framework\App\ObjectManagerFactory
\Magento\Framework\App\ObjectManager

路由
    配置文件中的 routes.xml
    数据库中的表
        url_rewrite
        catalog_url_rewrite_product_category
view 下的 layout 下的 xml 文件的命名方式通常是，都是小写字母
    routeid_controller_action
    如果 routeid 或 controller 或 action 里有下滑线或大写字母时要怎么处理？
action类的 execute 方法通常是返回一个 \Magento\Framework\View\Result\Page 对象

action类的 execute 方法大概就返回四种 result
    \Magento\Framework\View\Result\page
    \Magento\Framework\Controller\Result\Json
    \Magento\Framework\Controller\Result\Raw
    \Magento\Framework\Controller\Result\Forward 转发到其它 action
    \Magento\Framework\Controller\Result\Redirect http的重定向
这些类都继承自 \Magento\Framework\Controller\AbstractResult

如何加载 page_layout 和 layout 还是有一点模糊


bin
    magento
phpserver
    router.php
pub
    cron.php
    get.php
    health_check.php
    indxe.php
    static.php

无论哪个入口都会引用这个文件
app/bootstrap.php
    app/autoload.php
        app/etc/vendor_path.php

那些可以迅速定位问题的文件？各种入口？
http
    frontend
        vendor/magento/framework/App/FrontController.php
    backend
    rest
        vendor/magento/module-webapi/etc/webapi_rest/di.xml
            vendor/magento/module-webapi/Controller/Rest.php
                vendor/magento/module-webapi/Controller/Rest/RequestProcessorPool.php
                    vendor/magento/module-webapi/Controller/Rest/SchemaRequestProcessor.php
                    vendor/magento/module-webapi/Controller/Rest/SynchronousRequestProcessor.php 主要是这个
    graphql
        vendor\magento\module-graph-ql\etc\graphql\di.xml 在这个文件里，把 Magento\Framework\App\FrontControllerInterface 声明为
            Magento\GraphQl\Controller\GraphQl vendor\magento\module-graph-ql\Controller\GraphQl.php
            
            Magento\Framework\GraphQl\Query\QueryProcessor vendor\magento\framework\GraphQl\Query\QueryProcessor.php
            ScandiPWA\PersistedQuery\Query\QueryProcessor vendor\scandipwa\persisted-query\src\Query\QueryProcessor.php


            "vendor/webonyx/graphql-php/src/GraphQL.php:94 GraphQL\\GraphQL promiseToExecute",
            "vendor/webonyx/graphql-php/src/GraphQL.php:162 GraphQL\\Executor\\Executor promiseToExecute",
            "vendor/webonyx/graphql-php/src/Executor/Executor.php:156 GraphQL\\Executor\\ReferenceExecutor doExecute",
            "vendor/webonyx/graphql-php/src/Executor/ReferenceExecutor.php:215 GraphQL\\Executor\\ReferenceExecutor executeOperation",
            "vendor/webonyx/graphql-php/src/Executor/ReferenceExecutor.php:264 GraphQL\\Executor\\ReferenceExecutor executeFields",
            "vendor/webonyx/graphql-php/src/Executor/ReferenceExecutor.php:1195 GraphQL\\Executor\\ReferenceExecutor resolveField",
            "vendor/webonyx/graphql-php/src/Executor/ReferenceExecutor.php:550 GraphQL\\Executor\\ReferenceExecutor resolveFieldValueOrError",
                vendor\webonyx\graphql-php\src\Executor\ExecutionContext.php
                vendor\webonyx\graphql-php\src\Type\Definition\FieldDefinition.php
            "vendor/webonyx/graphql-php/src/Executor/ReferenceExecutor.php:623 Magento\\Framework\\GraphQl\\Query\\Resolver\\PromiseFactory Magento\\Framework\\GraphQl\\Query\\Resolver\\{closure}",
            vendor\magento\framework\GraphQl\Query\Resolver\PromiseFactory.php


            resolveType 和 resolve 有什么区别？
            从源码来看 magento2 中的 graphql 的 contect 的第一个 fieldResolver 都是 defaultFieldResolver
            从日志来看，似乎只有 fieldDef 和 exeContext 两种类型，又因为 exeContext 是 defaultFieldResolver ，所以只需要关注 fieldDef 就可以了
            然后 fieldDef 还有三种类型
                schemaMetaFieldDef
                typeMetaFieldDef
                typeNameMetaFieldDef

            vendor\magento\framework\GraphQl\Query\Resolver\PromiseFactory.php 这个文件是关键
                graphql 是如何加载到这个文件的？
                加在那个匿名函数里，可以通过 $resolver的类型 或 fieldName 或 path 来区分不同的请求
                get_class($resolver), $info->fieldName, join(PHP_EOL, $info->path)

console
    console
    cron

document.cookie="XDEBUG_SESSION=vscode"




从数据库里看，当前系统有这么多种支付方式
select
	sales_order_payment.method,
    count(sales_order_payment.method) as 'count'
FROM 
    sales_order_payment
group by sales_order_payment.method
order by count desc

从数据库里看，当前系统有这么多种送货方式
select
	shipping_method,
    count(shipping_method) as 'count'
FROM 
    sales_order
group by shipping_method
order by count desc

查看订单的支付方式
select
	sales_order.entity_id,
    sales_order.increment_id,
    sales_order.shipping_method,
    sales_order_payment.method AS payment_method,
    sales_order_payment.additional_information AS payment_info
FROM 
    sales_order
JOIN 
    sales_order_payment ON sales_order.entity_id = sales_order_payment.parent_id
WHERE sales_order.increment_id = 3100182449;
order by sales_order.entity_id desc
limit 100


查看一个订单下的产品
select
	sales_order.entity_id,
    sales_order.increment_id,
    sales_order.shipping_method,
    sales_order_item.product_id,
    sales_order_item.sku,
    sales_order_item.name,
    sales_order_item.product_type,
    sales_order_item.is_virtual
FROM 
    sales_order
JOIN 
    sales_order_item on sales_order.entity_id = sales_order_item.order_id
WHERE sales_order.increment_id = 3100182449;
WHERE sales_order.entity_id = 28546;
3100182449


-- 寻找可以下单的产品
select
	cpe.entity_id,
	cpe.sku,
	cpe.type_id,
	csi.item_id,
    csi.is_in_stock,
	csi.qty,
	css.stock_status,
	css.qty,
	cpei_status.value as 'prodcut status',
	cpei_stock.value as 'quantity_and_stock_status',
	cpei_approval.value as 'approval',
	cpei_visibility.value as 'visibility',
	cpe.created_at,
	cpe.updated_at
from catalog_product_entity cpe
left join catalog_product_entity_int cpei_status
    on cpe.row_id = cpei_status.row_id and cpei_status.attribute_id = (
        select attribute_id from eav_attribute where attribute_code = 'status' and backend_type = 'int'
    )
left join catalog_product_entity_int cpei_stock
    on cpe.row_id = cpei_stock.row_id and cpei_stock.attribute_id = (
        select attribute_id from eav_attribute where attribute_code = 'quantity_and_stock_status' and backend_type = 'int'
    )
left join catalog_product_entity_int cpei_approval
    on cpe.row_id = cpei_approval.row_id and cpei_approval.attribute_id = (
        select attribute_id from eav_attribute where attribute_code = 'approval' and backend_type = 'int'
    )
left join catalog_product_entity_int cpei_visibility
    on cpe.row_id = cpei_visibility.row_id and cpei_visibility.attribute_id = (
        select attribute_id from eav_attribute where attribute_code = 'visibility' and backend_type = 'int'
    )
left join cataloginventory_stock_item csi on cpe.entity_id = csi.product_id
left join cataloginventory_stock_status css on cpe.entity_id = css.product_id
WHERE
    cpei_status.value = 1 AND
    cpei_stock.value =1 AND
    csi.is_in_stock = 1 AND
    css.stock_status = 1 AND
    csi.qty > 0 AND
    cpei_visibility.value IN (4, 2) AND
    cpei_approval.value IN (4, 2) AND
    ((cpe.created_in <= UNIX_TIMESTAMP(NOW())) AND (cpe.updated_in > UNIX_TIMESTAMP(NOW())))
ORDER BY cpe.entity_id desc
limit 100;

这句sql 修改一下可以用作 eav 属性的筛选，查看产品库存，筛选有库存或没有库存的产品

更新库存后，产品依然在不可售状态，额可以试试刷新索引 cataloginventory_stock



如果 http 头里存在这个字段 X-Requested-With ，而且这个字段的值是 XMLHttpRequest 那么这就是一个 ajax 请求
在控制器里可以这样判断
$isAjax = $this->getRequest()->isXmlHttpRequest() vendor\laminas\laminas-http\src\Request.php
$isAjax = $this->getRequest()->isAjax() lib\internal\Magento\Framework\App\Request\Http.php
    除了 isXmlHttpRequest 还会判断参数里有没有 ajax 或 isAjax
    所以 isAjax() 应该会准确一些

在控制器里可以像这样输出 json 字符串
    public function execute()
    {
        /** @var \Magento\Framework\Controller\Result\Json $result */
        $result = $this->resultFactory->create(\Magento\Framework\Controller\ResultFactory::TYPE_JSON);
        return $result->setData(['isAjax' => $this->getRequest()->isAjax()]);
    }



在 Magento 2 中，Integration（集成）是一种用于安全地授权第三方系统（如外部应用程序、服务或自定义模块）访问 Magento API 的机制。
它基于 OAuth 1.0a 协议，允许开发者创建具有特定权限的“集成账户”，从而实现对 Magento 后台数据的安全访问，而无需使用真实用户的登录凭证。
System > Integrations

select
    *
FROM 
    sales_order
WHERE sales_order.increment_id = 3100182449 \G

select
	sales_order_payment.*
FROM 
    sales_order
JOIN 
    sales_order_payment ON sales_order.entity_id = sales_order_payment.parent_id
WHERE sales_order.increment_id = 3100182449 \G




select
    *
FROM 
    sales_order
LEFT JOIN
    sales_order_item on sales_order.entity_id = sales_order_item.order_id
WHERE sales_order.increment_id = 3301844358 \G


SELECT x.* FROM core_config_data x
WHERE value like '%sales%';





select
    entity_id,
    is_virtual,
    customer_id,
    email_sent,
    send_email,
    increment_id,
    customer_email,
    club_member_id,
    area_code,
    created_at,
    updated_at
FROM 
    sales_order
WHERE sales_order.increment_id = 3100182449 \G



Product 类的继承链路
\Magento\Catalog\Model\Product
\Magento\Catalog\Model\AbstractModel
\Magento\Framework\Model\AbstractExtensibleModel
\Magento\Framework\Model\AbstractModel
\Magento\Framework\DataObject
\ArrayAccess

关注 setData 和 getData 两个方法
数据保存在哪里
    数据库 文件 redis es 其它api
数据在什么时候设置
    setData
数据在什么时候修改
    setData
数据在什么时候获取
    getData

极端情况下的 \Magento\Framework\DataObject::class 的拦截日志
    找到关键的 key
    各个赋值位置和调用位置
    _data 的位置
    用这样的方式打断点或加日志
        if ($key == '' && $this instanceof \Magento\Framework\View\Element\Template) {
            $a = 1;
            debug_trace_logger()
        }
但有一些类会重写 setData 方法
同理可以应用在 getData 方法，查看属性在哪些地方被调用了

寻找某个属性赋值的位置
    一般的模型
        对应的 set 方法
        vendor\magento\framework\Model\AbstractModel.php
            setData 可以先加断点，但不要激活，觉得运行到差不多的位置时再激活断点
    那种 api data
        对应的 set 方法
        通常会有一个类似于这样的方法 populateWithArray


用于打印 magento2 对象属性的方法
```php
    $trace_serialize_arr = function($var, $count = 0) use (&$trace_serialize_arr) {
        $ret = null;
        $count++;
        if ($count > 6) {
            $ret = '[MAX DEPTH]';
        } else if (is_string($var)) {
            $var = trim($var);
            $var = preg_replace('/\r\n/', "\n", $var);
            $var = preg_replace('/\n/', '\n', $var);
            $ret = htmlspecialchars($var);
        } else if (is_array($var)) {
            $ret = [];
            foreach ($var as $k => $v) {
                $ret[$k] = $trace_serialize_arr($v, $count);
            }
        } else if (is_object($var)) {
            $a = new \ReflectionClass('\\' . get_class($var));
            if (strpos($a->getName(), 'Interceptor') !== false && strpos($a->getFileName(), 'generated') !== false) {
                $a = $a->getParentClass();
            }
            $ret = ['name' => $a->getName(), 'fileName' => $a->getFileName()];
            foreach ($a->getProperties() as $property) {
                if ($property->isPublic()) {
                    if ($property->isStatic()) {
                        $ret['public static ' . $property->getName()] = $trace_serialize_arr($property->getValue(), $count);
                    } else {
                        $ret['public ' . $property->getName()] = $trace_serialize_arr($property->getValue($var), $count);
                    }
                } else {
                    $property->setAccessible(true);
                    if ($property->isStatic()) {
                        $ret['Accessible static ' . $property->getName()] = $trace_serialize_arr($property->getValue(), $count);
                    } else {
                        $ret['Accessible ' . $property->getName()] = $trace_serialize_arr($property->getValue($var), $count);
                    }
                }
            }
            $ret['methods'] = implode(' ', array_map(
                function($item) {return $item->getName();},
                $a->getMethods()
            ));
            if ($a->hasMethod('getData')) {
                $methodInstance = $a->getMethod('getData');
                if ($methodInstance->isPublic()) {
                    try {
                        // $nextVar = $methodInstance->invoke($var, 'getData');
                        $nextVar = $var->getData();
                        $ret['getData'] = $trace_serialize_arr($nextVar, $count);
                    } catch (\Throwable $e) {
                    }
                }
            }
            if ($a->hasMethod('getCustomAttributes')) {
                $methodInstance = $a->getMethod('getCustomAttributes');
                if ($methodInstance->isPublic()) {
                    try {
                        $ret['getCustomAttributes'] = [];
                        $nextVar = $var->getCustomAttributes();
                        if (!is_array($nextVar)) {
                            $ret['getCustomAttributes'] = $trace_serialize_arr($nextVar, $count);
                        } else {
                            foreach ($nextVar as $customAttribute) {
                                if ($customAttribute instanceof \Magento\Framework\Api\AttributeInterface) {
                                    $ret['getCustomAttributes'][$customAttribute->getAttributeCode()] = $trace_serialize_arr($customAttribute->getValue(), $count);
                                } else {
                                    $ret['getCustomAttributes'][] = $trace_serialize_arr($customAttribute, $count);
                                }
                            }
                        }
                    } catch (\Throwable $e) {
                    }
                }
            }
            if ($a->hasMethod('getExtensionAttributes')) {
                $methodInstance = $a->getMethod('getExtensionAttributes');
                if ($methodInstance->isPublic()) {
                    try {
                        $nextVar = $var->getExtensionAttributes();
                        $ret['getExtensionAttributes'] = $trace_serialize_arr($nextVar, $count);
                    } catch (\Throwable $e) {
                        \Magento\Customer\Api\Data\CustomerExtension::class;
                    }
                }
            }
            if ($a->hasMethod('__toArray')) {
                $methodInstance = $a->getMethod('__toArray');
                if ($methodInstance->isPublic()) {
                    try {
                        $nextVar = $var->__toArray();
                        $ret['__toArray'] = $trace_serialize_arr($nextVar, $count);
                    } catch (\Throwable $e) {
                    }
                }
            }
        } else {
            $ret = $var;
        }
        return $ret;
    };

    print_r($trace_serialize_arr($customerDataObject));
```

<pre data-flg="debugger" style="display:none;">
<?php
    // vendor/magento/module-backend/view/adminhtml/templates/page/js/components.phtml 加在这个文件，那么后台几乎每个页面都会生效
    // vendor/magento/module-theme/view/frontend/templates/js/cookie_status.phtml 加在这个文件，那么前台几乎每个页面都会生效
    // require(['jquery'], function($){console.log($('pre[data-flg="debugger"]'))});
    // jQuery('pre[data-flg="debugger"]');
    // document.querySelectorAll('pre[data-flg="debugger"]');
try {
    $request = $block->getRequest();
    echo 'this ' . get_class($this);echo PHP_EOL;
    echo 'block ' . get_class($block);echo PHP_EOL;
    echo 'request ' . get_class($request);echo PHP_EOL;
    echo 'ModuleName ' . $request->getModuleName();echo PHP_EOL;
    echo 'ActionName ' . $request->getActionName();echo PHP_EOL;
    if ($request instanceof \Magento\Framework\HTTP\PhpEnvironment\Request) {
        echo 'ModuleName '; var_dump($request->getModuleName());
        echo 'ControllerName '; var_dump($request->getControllerName());
        echo 'ActionName '; var_dump($request->getActionName());
        echo 'PathInfo '; var_dump($request->getPathInfo());
        echo 'RequestString '; var_dump($request->getRequestString());
        echo 'Params '; var_dump($request->getParams());
        echo 'Scheme '; var_dump($request->getScheme());
        echo 'UserParams '; var_dump($request->getUserParams());
        echo 'BaseUrl '; var_dump($request->getBaseUrl());
    }
    if ($request instanceof \Magento\Framework\App\Request\Http) {
        echo 'OriginalPathInfo '; var_dump($request->getOriginalPathInfo());
        echo 'PathInfo '; var_dump($request->getPathInfo());
        echo 'BasePath '; var_dump($request->getBasePath());
        echo 'FrontName '; var_dump($request->getFrontName());
        echo 'RouteName '; var_dump($request->getRouteName());
        echo 'ControllerModule '; var_dump($request->getControllerModule());
        echo 'BeforeForwardInfo '; var_dump($request->getBeforeForwardInfo());
        echo 'DistroBaseUrl '; var_dump($request->getDistroBaseUrl());
        echo 'FullActionName '; var_dump($request->getFullActionName());
    }
} catch (\Throwable $e) {
    echo $e->getFile() . ':' . $e->getLine() . PHP_EOL;
    echo $e->getMessage() . PHP_EOL . $e->getTraceAsString();
}
?>
</pre>

用于打印 magento2 对象属性的方法
```php
    $generateLayoutXml = function(\Magento\Framework\View\Layout $that, $name, $name2) use (&$generateLayoutXml) {
        $tmpBlock = null;
        if ($that->isUiComponent($name)) {
            $children = [];
            $type = 'UiComponent';
            $tmpBlock = $that->getUiComponent($name);
        } elseif ($that->isBlock($name)) {
            $children = [];
            $type = 'Block';
            $tmpBlock = $that->getBlock($name);
        } else {
            $children = $that->getChildNames($name);
            $type = 'Container';
        }
        $ret = [
            'key' => $name . ' => ' . $name2,
            // 'display' => $that->displayElement($name),
            'type' => $type,
        ];
        if (is_object($tmpBlock)) {
            $ret['block'] = get_class($tmpBlock);
            if ($tmpBlock instanceof \Magento\Framework\View\Element\Template) {
                $ret['template'] = $tmpBlock->getTemplate() . ' ' . $tmpBlock->getTemplateFile();
            }
        }

        $children = $that->getChildNames($name);
        if (count($children) > 0) {
            $ret['children'] = [];
            foreach ($children as $key) {
                $ret['children'][$key] = $generateLayoutXml($that, $key, '');
            }
        }

        return $ret;
    };

    // htmlspecialchars
    // $pagerBlock = $block->getChildBlock('sales.order.history.pager');
    $pagerBlock = $block->getChildBlock('pager');
    $layout = $block->getLayout();
    $layoutXml = $generateLayoutXml($layout, 'root', '');
    $element = $layoutXml;
    $mainEle = '';
    $pathKey = ['page.wrapper', 'main.content', 'columns', 'main', 'content'];
    while (count($pathKey) > 0) {
        if (is_array($element['children']) && count($element['children']) > 0) {
            $child = array_shift($pathKey);
            if (array_key_exists($child, $element['children'])) {
                if (count($pathKey) == 0) {
                    $mainEle = json_encode($element['children'][$child]);
                    break;
                }
                $element = $element['children'][$child];
            } else {
                break;
            }
        } else {
            break;
        }
    }
    echo json_encode($layoutXml);
```

Patch
事件
    vendor\magento\framework\Event\Manager.php dispatch
    vendor\magento\module-staging\Model\Event\Manager.php dispatch
插件
    就是 di.xml 里的 type > plugin
    vendor\magento\framework\Interception\Interceptor.php ___callPlugins
视图
配置
sql
    vendor\magento\zendframework1\library\Zend\Db\Adapter\Abstract.php query
cache
session
redis
es
    vendor\elasticsearch\elasticsearch\src\Elasticsearch\Connections\Connection.php performRequest
首选项(preference)
    就是 di.xml 里的 preference
依赖项替换
    就是 di.xml 里的 type > arguments

环境变量，原始输入，原始输出

除了 eav 之外还有一种 extension attribute


[
    '_REQUEST_URI' => $_SERVER['REQUEST_URI'] ?? null,
    '_GET' => $_GET ?? null,
    '_POST' => $_POST ?? null,
    '_FILES' => $_FILES ?? null,
    '_input' => file_get_contents("php://input"),
    '_SERVER' => $_SERVER ?? null,
    '_SESSION' => $_SESSION ?? null,
    // '_stdin' => file_get_contents("php://stdin") // 这一句在命令行里会等待输入
]


<?php

/*
sudo rm -rf app/code/Vendor
sudo rm -rf app/code/Vendor/ModuleName
php createModule.php
*/

$vendor = 'Vendor';
$moduleName = 'ModuleName';
$vendor = ucfirst($vendor);
$moduleName = ucfirst($moduleName);

$modulePath = 'app/code/' . $vendor . '/' . $moduleName;

mkdir($modulePath . '/etc', 0755, true);

$moduleContent = <<< EOF
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
    <module name="{$vendor}_{$moduleName}" setup_version="0.0.1"/>
</config>
EOF;

$composerName = strtolower($vendor) . '/' . strtolower($moduleName);
$composerContent = <<< EOF
{
    "name": "$composerName",
    "description": "N/A",
    "type": "magento2-module",
    "config": {
        "sort-packages": true
    },
    "autoload": {
        "files": [
            "registration.php"
        ],
        "psr-4": {
            "$vendor\\\\$moduleName\\\\": ""
        }
    }
}
EOF;

$registrationContent = <<< EOF
<?php
use Magento\Framework\Component\ComponentRegistrar;
ComponentRegistrar::register(ComponentRegistrar::MODULE, '{$vendor}_{$moduleName}', __DIR__);
EOF;

file_put_contents($modulePath . '/etc/module.xml', $moduleContent);
file_put_contents($modulePath . '/composer.json', $composerContent);
file_put_contents($modulePath . '/registration.php', $registrationContent);



在不新增文件的情况下，增加一个日志文件
di.xml 中大概写成这样
模块中的其它类如果要引用这个 虚拟类型 ，要在 di.xml 中显式声明
    <virtualType name="LocalDev\HelloModule\Model\Logger\Handler" type="Magento\Framework\Logger\Handler\Base">
        <arguments>
            <argument name="fileName" xsi:type="string">/var/log/localdev-hellomodule.log</argument>
        </arguments>
    </virtualType>
    <virtualType name="LocalDev\HelloModule\Model\Logger" type="Magento\Framework\Logger\Monolog">
        <arguments>
            <argument name="name" xsi:type="string">localdev-hellomodule</argument>
            <argument name="handlers" xsi:type="array">
                <item name="system" xsi:type="object">LocalDev\HelloModule\Model\Logger\Handler</item>
            </argument>
        </arguments>
    </virtualType>
    <type name="LocalDev\HelloModule\Model\Limiter">
        <arguments>
            <argument name="logger" xsi:type="object">LocalDev\HelloModule\Model\Logger</argument>
        </arguments>
    </type>



切换分支，然后打包一个模块
git fetch; git stash && \
git checkout branch-name && \
"/C/Program Files/7-Zip/7z.exe" a module-`date +%g%m%d%H%M` app/code/vendor/module && \
git switch - && \
git stash pop;

// 命令行里要有这句才会加载翻译
\Magento\Framework\Phrase::setRenderer($objectManager->get(\Magento\Framework\Phrase\Renderer\Translate::class));

// 这种写法可以在命令行里模拟某个环境
/** @var \Magento\Store\Model\App\Emulation */
$emulation = $objectManager->get(\Magento\Store\Model\App\Emulation::class);
$emulation->startEnvironmentEmulation($storeId, \Magento\Framework\App\Area::AREA_FRONTEND, true);

sleep(2);
$emulation->stopEnvironmentEmulation();




基于 php8.1 phpuint9.5 的 写在根目录的 测试用例
php vendor/bin/phpunit ./LogoUrlTest.php
<?php

declare(strict_types=1);

require_once __DIR__ . '/vendor/autoload.php';

use PHPUnit\Framework\Attributes\DataProvider;
use PHPUnit\Framework\TestCase;

function buildLogoUrl(string $logoUrl, string $storeCode): string
{
    return match ($storeCode) {
        'zh_Hant' => rtrim($logoUrl, '/') . '/zh.html',
        'en_US'      => rtrim($logoUrl, '/') . '/en.html',
        default      => $logoUrl,
    };
}

final class LogoUrlTest extends TestCase
{
    /**
     * @dataProvider logoUrlProvider
     */
    public function testBuildLogoUrl(string $baseUrl, string $storeCode, string $expected): void
    {
        $this->assertSame($expected, buildLogoUrl($baseUrl, $storeCode));
    }

    public static function logoUrlProvider(): array
    {
        return [
            // 命中的 store code
            '繁体'           => ['https://example.com', 'zh_Hant', 'https://example.com/zh.html'],
            '美国英文'        => ['https://example.com', 'en_US',       'https://example.com/en.html'],

            // 未命中，走 default 分支，文件名为空
            '未知store code'  => ['https://example.com', 'fr_FR',       'https://example.com'],
            '空store code'    => ['https://example.com', '',            'https://example.com'],

            // rtrim 行为：末尾有斜杠 / 多个斜杠时不应产生双斜杠
            '末尾带一个斜杠'  => ['https://example.com/',  'en_US',     'https://example.com/en.html'],
            '末尾带多个斜杠'  => ['https://example.com///', 'en_US',    'https://example.com/en.html'],

            // 带路径的 base url
            '带子路径'        => ['https://example.com/static/media', 'zh_Hant', 'https://example.com/static/media/zh.html'],
        ];
    }
}


routes.xml 和 <controllerPath> 都是必须的

Magento 2 的 URL 到控制器映射规则
    <frontName>/<controllerPath>/<actionClass>
其中：
    frontName：路由前缀，一般在 router.xml 里配置，区分大小写，一般是小写
    controllerPath：控制器目录路径，URL 中用 _ 表示子目录分隔，全部小写
    actionClass：动作类名，首字母小写，Magento 会自动转成首字母大写类名
除此之外，admin后台，还有要给 admin前缀
    admin前缀/<frontName>/<controllerPath>/<actionClass>
理论上，也可以自己增加其它前缀，只是需要修改的文件有一点多
    新建 router类 和 url类
        router类 用于 把 url 解释到对应的控制器
        url类 用于 生成 url
    修改di.xml
        把路由器挂进 RouterList
        <type name="Magento\Framework\App\AreaList">
            <arguments>
                <argument name="areas" xsi:type="array">
                    <item name="myarea" xsi:type="array">
                        <item name="frontName" xsi:type="string">myarea</item>
                        <item name="router" xsi:type="string">myarea</item>
                    </item>
                </argument>
            </arguments>
        </type>
        <type name="Magento\Framework\App\RouterList">
            <arguments>
                <argument name="routerList" xsi:type="array">
                    <item name="myarea" xsi:type="array">
                        <item name="class" xsi:type="string">Vendor\Module\App\Router\Myarea</item>
                        <item name="disable" xsi:type="boolean">false</item>
                        <item name="sortOrder" xsi:type="string">10</item>
                    </item>
                </argument>
            </arguments>
        </type>

生成 url
    一般的 url \Magento\Framework\Url::class vendor/magento/framework/Url.php
        注释里有详细的解释，url的各部分
    后台的 url \Magento\Backend\Model\Url::class vendor/magento/module-backend/Model/Url.php
        继承自 \Magento\Framework\Url::class
        这里会默认 加上 admin前缀

把 url 解释到对应的控制器
直接"把 URL 解释成控制器"的是路由器类：
    前台是 Magento\Framework\App\Router\Base（standard 路由器）。
    后台是 Magento\Backend\App\Router，
但真正完成"URL 段 → 类名"这步翻译的是它内部调用的 Magento\Framework\App\Router\ActionList::get()

完整调度链
index.php
  └─ Bootstrap::run()
      └─ App\Http::launch()                        ① 入口：取 URL 第一段(frontName)
          ├─ Request\Http::getFrontName()          ② 切出第一段
          ├─ AreaList::getCodeByFrontName()        ③ frontName → areaCode（adminhtml / frontend / ...）
          │     并加载 etc/{areaCode}/di.xml
          └─ FrontController::dispatch()           ④ 遍历 RouterList
                └─ Router::match($request)         ⑤ 逐个路由器尝试匹配
                      ├─ parseRequest()            ⑥ 把路径切成 frontName/controller/action
                      ├─ Route\Config::getModulesByFrontName()   ⑦ frontName → 模块列表（读 routes.xml）
                      ├─ ActionList::get()         ⑧ 拼出控制器类名、校验合法性  ← 真正的"翻译"在这
                      └─ ActionFactory::create()   ⑨ 实例化控制器
                └─ ActionInterface::dispatch()     ⑩ 调用控制器的 dispatch() → execute()

各类的职责
| 类                                                                  | 职责                                                                                                       |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `Magento\Framework\App\Http`                                       | 应用入口，启动调度                                                                                                |
| `Magento\Framework\App\Request\Http`                               | 从 URL 提取 frontName / pathInfo                                                                            |
| `Magento\Framework\App\AreaList`                                   | frontName → 区域                                                                                           |
| `Magento\Framework\App\FrontController`                            | 拿着 RouterList 逐个路由器问"你能处理吗"，拿到 action 实例后调它的 `dispatch()`                                                |
| `Magento\Backend\App\Router` / `Magento\Framework\App\Router\Base` | 按固定段数解析路径，决定 moduleFrontName / controller / action                                                       |
| `Magento\Framework\App\Route\Config`                               | 查 routes.xml：frontName → 模块名列表                                                                           |
| `Magento\Framework\App\Router\ActionList`                          | **核心翻译器**：把 模块 + 区域前缀 + controller + action 拼成类名（下划线转命名空间、strtolower 后查扫描缓存），并校验必须是 `ActionInterface` 子类 |
| `Magento\Framework\App\ActionFactory`                              | 通过 ObjectManager 实例化控制器                                                                                  |


两个补充
    前台不止一个路由器。
        frontend 区域的 RouterList 按 sortOrder 依次是：urlrewrite（Magento\UrlRewrite\Controller\Router，处理数据库里的 URL 重写，商品页 /xxx.html 就是它先改写成内部路径再放行）、standard（Base）、default（兜底）。
        所以前台 URL 可能先被改写再进 Base 路由器。后台则只有 admin + default 两个。
    匹配失败的出口：
        所有路由器都返回 null 时，FrontController 抛 "No route matched" 异常 → 404 页；
        后台因为 $applyNoRoute = true，在 admin 路由器内部就直接转到 noroute 控制器了。

路由 对应的 layout.xml
layout/<frontName>_<controllerPath>_<actionClass>.xml
这里的 controllerPath 可以直接包含 _
magento 原生的 layout 是全部小写，新建的 layout 也尽量保持小写



magento2 的后台登录流程
vendor\magento\module-backend\App\AbstractAction.php dispatch
vendor\magento\module-backend\App\Action\Plugin\Authentication.php
    aroundDispatch
    _processNotLoggedInUser 这个位置还有一个 formkey validate vendor/magento/framework/Data/Form/FormKey/Validator.php validate
    _performLogin 在这个位置完成登录，从源码看只要后台的请求带有 登录的参数就会执行登录的流程 login[username] login[password]
        $this->_auth->login($username, $password);
vendor\magento\module-backend\Controller\Adminhtml\Auth\Login.php execute
    public function execute()
    {
        if ($this->http->getMethod() == \Magento\Framework\App\Request\Http::METHOD_POST && !$this->_auth->isLoggedIn()) {
            $username = 'ricardo';
            $password = 'Admin@123';
            $this->_auth->login($username, $password);
        }
vendor\magento\module-backend\Model\Auth.php login
vendor\magento\module-user\Model\User.php
    login
    authenticate 验证密码在这个方法里 这个方法不能直接返回true
    admin_user_authenticate_before
        vendor\magento\module-security\Observer\AdminUserAuthenticateBefore.php
        vendor\magento\module-captcha\Observer\CheckUserLoginBackendObserver.php
        vendor\magento\module-re-captcha-user\Observer\LoginObserver.php
        vendor\mageplaza\module-google-recaptcha\Observer\Adminhtml\Login.php
    app\code\HKT\AdminPortal\Plugin\User\Model\UserPlugin.php aroundVerifyIdentity
    verifyIdentity 这个方法返回真，后台各个需要验证密码的位置都可以绕过了，验证 admin_user.is_active 也是在这个位置
        vendor\magento\framework\Encryption\Encryptor.php
            validateHash
            isValidHash
    admin_user_authenticate_after
        app\code\HKT\AdminPortal\Plugin\User\Observer\Backend\AuthObserverPlugin.php
        vendor\magento\module-user\Observer\Backend\AuthObserver.php execute 这个方法直接在最开始那里返回即可

这是重定向后的控制器
vendor\magento\module-backend\Controller\Adminhtml\Index\Index.php execute
/vendor/magento/framework/HTTP/PhpEnvironment/Response.php
vendor/magento/framework/Session/Validator.php _validate 这个方法也要改为 return true;

authenticate 返回 $result 需要是 true ，即使关了验证，密码也要符合规则



magento2 的前台登录流程
vendor\magento\module-customer\Model\Authentication.php authenticate 验证密码在这个方法里
vendor\magento\framework\Encryption\Encryptor.php validateHashVersion 这个方法也要返回 true 不然很容易就报错了
vendor\magento\module-customer\Model\Session.php
    在构造方法最后的位置加上一行，这样无论打开什么页面都已经是登录好的了
        $this->setCustomerId(608); // 608 是 customer id
    isLoggedIn
        或者在这个方法里加上 $this->setCustomerId(608); // 608 是 customer id


后台登录
前台登录
rest graphql 的 token


开启模板提示（Template Hints）
Stores -> Configuration -> Advanced -> Developer -> Debug
设置完之后，再 c:c 一次就生效了
默认情况下，url 里加上这个参数就可以看到效果了
    ?templatehints=magento
也可以通过命令行启用
    php bin/magento dev:template-hints:enable



send_email	发送意图（配置标记）	1（需要发送） 0 或 NULL（不发送）
email_sent	发送状态（结果标记）	1（已发送）   0 或 NULL（未发送）


通过 id 打开 PLP （Product Listing Page产品列表页）
/catalog/category/view/id/{分类ID}

通过 id 打开 PDP （Product Detail Page产品详情页） 
/catalog/product/view/id/{产品ID}

-->

