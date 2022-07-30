##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!pscr\lib\router\router
===============Class router
* Class name:router
* Namespace:\pscr\lib\router* This class implements:[pscr\lib\model\i_router](pscr-lib-model-i_router)Properties
----------
###instanceprivate  instance



* Visibility: **private**
###settingsprivate  settings



* Visibility: **private**
###rendererprivate  renderer



* Visibility: **private**
###parentprivate  parent



* Visibility: **private**
###selected_routeprivate  selected_route



* Visibility: **private**
###requestprivate  request



* Visibility: **private**Methods
-------
###_\pscr\lib\router\router pscr\lib\router\router::_()



* Visibility: **public*** This method is **static**.
###__constructmixed pscr\lib\router\router::__construct(string routes_file)router constructor.



* Visibility: **private**#### Arguments*routes_file **string**
###set_parent$this pscr\lib\router\router::set_parent(router)



* Visibility: **private**#### Arguments*router **mixed**
###set_selected$this pscr\lib\router\router::set_selected(route)



* Visibility: **private**#### Arguments*route **mixed**
###get_selected_route_entry_file_namemixed pscr\lib\model\i_router::get_selected_route_entry_file_name()



* Visibility: **public*** This method is defined by[pscr\lib\model\i_router](pscr-lib-model-i_router)
###get_selected_route_entry_class_namemixed pscr\lib\model\i_router::get_selected_route_entry_class_name()



* Visibility: **public*** This method is defined by[pscr\lib\model\i_router](pscr-lib-model-i_router)
###get_selected_route_entry_path_namemixed pscr\lib\model\i_router::get_selected_route_entry_path_name()



* Visibility: **public*** This method is defined by[pscr\lib\model\i_router](pscr-lib-model-i_router)
###get_selected_route_matchmixed pscr\lib\router\router::get_selected_route_match()



* Visibility: **public**
###get_selected_routemixed pscr\lib\model\i_router::get_selected_route()



* Visibility: **public*** This method is defined by[pscr\lib\model\i_router](pscr-lib-model-i_router)
###get_selected_route_content_typemixed pscr\lib\router\router::get_selected_route_content_type()



* Visibility: **public**
###create_renderer$this pscr\lib\router\router::create_renderer(renderer)



* Visibility: **private**#### Arguments*renderer **mixed**
###get_renderermixed pscr\lib\model\i_router::get_renderer()



* Visibility: **public*** This method is defined by[pscr\lib\model\i_router](pscr-lib-model-i_router)
###get_routemixed pscr\lib\model\i_router::get_route(uri)



* Visibility: **public*** This method is defined by[pscr\lib\model\i_router](pscr-lib-model-i_router)#### Arguments*uri **mixed**