Typesetter treats Addon-Areas different from [Extra Areas](https://github.com/gtbu/Typesetter5.2/wiki/Extra-Areas) in themes !

* gpOutput::Get('Extra', 'Area_name'); may throw a user notice in Addons like : \gp\tool\Output::Area() must be called before all other output functions

* gpOutput::Fetch('Extra', 'Area_name'); may sometimes solve the problem. 

* [GetAddonText](https://github.com/gtbu/Typesetter5.2/blob/master/include/tool/Output.php#L1374) (action)
            May be used for editable one line Texts in addons 


**A final solution** (in development) is a different function like 
````
$file = $dataDir . '/data/_extra/Addon1_items/page.php';
if( !\gp\admin\Content\Extra::AreaExists('Addon1_items') ){
    \gp\tool\Files::SaveData($file, 'file_sections', [
        ['type' => 'text', 'content' => '<p>Here serveral lines editing…</p>'],
    ]);
}

// Output – functions without registration (Theme, Addon-Hook)

echo \gp\tool\Output\Extra::GetExtra('Minishop_items');

````
or  
````
function gp_area_safe($name, $html){
    global $gpOutConf;
    $key = '[text]' . $name;
    if( isset($gpOutConf[$key]) ){ return; } // let it  if already registered
    $gpOutConf[$key] = [
        'method' => ['\gp\tool\Output', 'GetAreaOut'],
        'html'   => $html,
    ];
}

// Call in the code
gp_area_safe('Addon_area', '<div class="addon-box">%s</div>');
echo gpOutput::Get('[text]Addon_area', 'Your Text'); // Output
````