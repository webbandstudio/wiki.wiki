## Opportunity to upload and to use SVG-Images

Add this code to function.php:

~~~~
function custom_mtypes( $m ){
    $m['svg'] = 'image/svg+xml';
    $m['svgz'] = 'image/svg+xml';
    return $m;
}
add_filter( 'upload_mimes', 'custom_mtypes' );

function custom_admin_head() {
    $css = '';
    $css = '.postbox .inside img[src$=".svg"] { width: 100% !important; height: auto !important; }';
    echo '<style type="text/css">'.$css.'</style>';
}
add_action('admin_head', 'custom_admin_head');
~~~~