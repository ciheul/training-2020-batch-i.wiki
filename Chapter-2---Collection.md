* List Controller

```namespace App\Http\Controllers\Api\PurchaseOrder;

use Illuminate\Support\Facades\DB;
use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Str;

class PurchaseOrderController extends Controller
{
    public function get(Request $req)
    {
        // get filter
        $pid = $req->input('pid');
        $ubis = $req->input('ubis');
        $nomor_po = $req->input('po');
        $nomor_pr = $req->input('pr');
        $username = $req->input('user');
        $minValue = $req->input('min_price');
        $maxValue = $req->input('max_price');
        $flData = $req->input('fl_data');
        $flOuts = $req->input('fl_outs');
        $page = $req->input('page');
        $limit = $req->input('limit');
        $minDate = $req->input('mindate');
        $maxDate = $req->input('maxdate');
        $projectType = $req->input('project_type');

        // ordering
        $ordering = $req->input('ordering');
        
        // build query
        $result = DB::table('purchase_order')
            ->when($pid, function ($query, $pid) {
                return $query->where('pid', 'like','%' . $pid . '%');
            })
            ->when($nomor_po, function ($query, $nomor_po) {
                return $query->where('nomor_po', 'like','%' . $nomor_po . '%');
            })
            ->when($nomor_pr, function ($query, $nomor_pr) {
                return $query->where('nomor_pr', 'like','%' . $nomor_pr . '%');
            })
            ->when($minValue, function ($query, $minValue) {
                return $query->where('total_harga', '>=', $minValue);
            })
            ->when($maxValue, function ($query, $maxValue) {
                return $query->where('total_harga', '<=', $maxValue);
            })
            ->when($minDate, function ($query, $minDate) {
                return $query->where('date_cutoff', '>=', $minDate);
            })
            ->when($maxDate, function ($query, $maxDate) {
                return $query->where('date_cutoff', '<=', $maxDate);
            })
            ->when($username, function ($query, $username) {
                return $query->where('user', $username);
            })
            ->when($ubis, function ($query, $ubis) {
                return $query->where('ubis', $ubis);
            })
            ->when($flData, function ($query, $flData) {
                return $query->where('fl_data', $flData);
            })
            ->when($flOuts, function ($query, $flOuts) {
                return $query->where('fl_outs', $flOuts);
            })
            ->when($projectType, function ($query, $projectType) {
                return $query->where('project_type', $projectType);
            })
            ->when($ordering, function ($query, $ordering) {
                $order = 'asc';
                if (Str::contains($ordering, '-')){
                    $order = 'desc';
                    $ordering = substr($ordering, 1);
                }
                return $query->orderBy($ordering, $order);
            })
            ->paginate($limit);

        // return response
        return response()->json([ 'data' => $result ], 200);

    }


   
}

```

* List JS

```
$(document).ready(function() {  

  $('#min_price').mask('000.000.000.000', { reverse: true });
  $('#max_price').mask('000.000.000.000', { reverse: true });  

  /* UTILITY */
  var u = {
    // extract parameters from current url
    extractParams: function() {
      var that = this;

      // check whether parameters exist by searching for ?
      var currentUrl = window.location.href;

      if (currentUrl.indexOf('?') < 0) {
        return {};
      }

      currentUrl = currentUrl.replace('#', '');

      var paramsList = currentUrl.split('?')[1].split('&');
      
      var params = {};
      paramsList.forEach(function(i) {
        var key = i.split('=')[0];

        // decodeURI convert %20 to space
        var value = decodeURI(i.split('=')[1]);

        params[key] = value;
      });

      if (params.hasOwnProperty('page')) {
        params['page'] = parseInt(params['page']);
      }

      if (!params.hasOwnProperty('limit')) {
        params['limit'] = 50;
      }
      
      return params;
    },

    buildUrl: function(pathname, params) {
      return pathname + '?' + $.param(params).split('%2C').join(',');
    }
  };


  /* FILTER */
  var filterView = {
    props: {
      utility: u,
      poListTable: null,
      poList: null,
    },

    render: function(params){
      this.renderPOFilter(params),
      this.renderPRFilter(params),
      this.renderPIDFilter(params),
      this.renderUserFilter(params),
      this.renderUbisFilter(params),
      this.renderMinPriceFilter(params),
      this.renderMaxPriceFilter(params),
      this.renderProjectTypeFilter(params),
      this.renderFlDataFilter(params),
      this.renderFlOutsFilter(params)
    },

    checkUrl: function(params){
      var that = this;

      if (!params.hasOwnProperty('page')){
        params['page'] = 1;
      }

      if (!params.hasOwnProperty('limit')){
        params['limit'] = 50;
      }

      return params;
    },

    baseUrl: function() {
      return $('#base_url').val();
    },
  
    // po filter
    renderPOFilter: function(params){
      if (params['po'] !== undefined){
        $('#po').val(params['po']).trigger('input');
      }
      this.bindPOFilter();
    },
    bindPOFilter: function(){
      var that = this;
      $('#po').keyup(function(event){
        if ($('#po').is(":focus") && event.key == "Enter"){
          var params = that.props.utility.extractParams();

          params = that.checkUrl(params);

          if ($("#po").val() === '' && params.hasOwnProperty('po')){
            delete params['po'];
          } if ($("#po").val() === '' && !params.hasOwnProperty('po')){
            // do nothing
          } else {
            params['po'] = $('#po').val().split('.').join(''); 
          }

          // call api
          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {
              that.props.poList.getPoList(params);
            });

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('poListWithPO',
                                   'PO List With PO',
                                   historyUrl);
        }
      });
    },

    // pr filter
    renderPRFilter: function(params){
      if (params['pr'] !== undefined){
        $('#pr').val(params['pr']).trigger('input');
      }
      this.bindPRFilter();
    },
    bindPRFilter: function(){
      var that = this;
      $('#pr').keyup(function(event){
        if ($('#pr').is(":focus") && event.key == "Enter"){
          var params = that.props.utility.extractParams();

          params = that.checkUrl(params);

          if ($("#pr").val() === '' && params.hasOwnProperty('pr')){
            delete params['pr'];
          } if ($("#pr").val() === '' && !params.hasOwnProperty('pr')){
            // do nothing
          } else {
            params['pr'] = $('#pr').val().split('.').join(''); 
          }

          // call api
          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {
              that.props.poList.getPoList(params);
            });

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('prListWithPO',
                                   'PR List With PO',
                                   historyUrl);
        }
      });
    },

    // pid filter
    renderPIDFilter: function(params){
      if (params['pid'] !== undefined){
        $('#pid').val(params['pid']).trigger('input');
      }
      this.bindPRFilter();
    },
    bindPIDFilter: function(){
      var that = this;
      $('#pid').keyup(function(event){
        if ($('#pid').is(":focus") && event.key == "Enter"){
          var params = that.props.utility.extractParams();

          params = that.checkUrl(params);

          if ($("#pid").val() === '' && params.hasOwnProperty('pid')){
            delete params['pid'];
          } if ($("#pid").val() === '' && !params.hasOwnProperty('pid')){
            // do nothing
          } else {
            params['pid'] = $('#pid').val().split('.').join(''); 
          }

          // call api
          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {
              that.props.poList.getPoList(params);
            });

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('pidListWithPO',
                                   'PID List With PO',
                                   historyUrl);
        }
      });
    },

    // user
    renderUserFilter: function(params){
      var that = this;
      
      $.get(that.baseUrl() + '/api/purchaseorder/users', {}, function(response){
        $('#user-dropdown-menu').empty();

        var user  = null;

        response.data.forEach(function(o){
          var t = '<div class="item" data-value="' + o.user + '">'
          + o.user + '</div>';
          $('#user-dropdown-menu').append(t);

          if (o.user === params['user']) {
            user = o.user ;
          }
        });
      });

      this.bindUserFilter();
    },
    bindUserFilter: function(){
      var that = this;
      $('#user-dropdown').dropdown({
        onChange: function(value, text, $selectedItem){
          var params = that.props.utility.extractParams();          
          
          params['page'] = 1;
          that.props.poListTable.props.currentPage = params['page'];

          params['user'] = value; 
          params = that.checkUrl(params);

          if ($('[name=user]').val() === ''
              && params.hasOwnProperty('user')) {            
            delete params['user'];
          }

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('poListByUser',
                                   'PO List By User',
                                   historyUrl);

          that.props.poList.getPoList(params);
        }
      });
    },

    // ubis
    renderUbisFilter: function(params){
      var that = this;
      
      $.get(that.baseUrl() + '/api/purchaseorder/ubis', {}, function(response){
        $('#ubis-dropdown-menu').empty();

        var ubis  = null;

        response.data.forEach(function(o){
          var t = '<div class="item" data-value="' + o.ubis + '">'
          + o.ubis + '</div>';
          $('#ubis-dropdown-menu').append(t);

          if (o.ubis === params['ubis']) {
            ubis = o.ubis ;
          }
        });
      });

      this.bindUbisFilter();
    },
    bindUbisFilter: function(){
      var that = this;
      $('#ubis-dropdown').dropdown({
        onChange: function(value, text, $selectedItem){
          var params = that.props.utility.extractParams();          
          
          params['page'] = 1;
          that.props.poListTable.props.currentPage = params['page'];

          params['ubis'] = value; 
          params = that.checkUrl(params);

          if ($('[name=ubis]').val() === ''
              && params.hasOwnProperty('ubis')) {            
            delete params['ubis'];
          }

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('poListByUbis',
                                   'PO List By Ubis',
                                   historyUrl);

          that.props.poList.getPoList(params);
        }
      });
    },


    // min price filter
    renderMinPriceFilter: function(params){
      if (params['min_price'] !== undefined){
        $('#min_price').val(params['min_price'])
                       .mask('000.000.000.000', { reverse: true })
                       .trigger('input');
      }
      this.bindMinPriceFilter();
    },
    bindMinPriceFilter: function(){
      var that = this;
      $('#min_price').keyup(function(event){
        if ($('#min_price').is(":focus") && event.key == "Enter"){
          var params = that.props.utility.extractParams();

          params = that.checkUrl(params);

          if ($("#min_price").val() === '' && params.hasOwnProperty('min_price')){
            delete params['min_price'];
          } if ($("#min_price").val() === '' && !params.hasOwnProperty('min_price')){
            // do nothing
          } else {
            params['min_price'] = $('#min_price').val().split('.').join(''); 
          }

          // call api
          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {
              that.props.poList.getPoList(params);
            });

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('minPriceListWithPO',
                                   'Min Price List With PO',
                                   historyUrl);
        }
      });
    },

    // max price filter
    renderMaxPriceFilter: function(params){
      if (params['max_price'] !== undefined){
        $('#max_price').val(params['max_price'])
                       .mask('000.000.000.000', { reverse: true })
                       .trigger('input');
      }
      this.bindMaxPriceFilter();
    },
    bindMaxPriceFilter: function(){
      var that = this;
      $('#max_price').keyup(function(event){
        if ($('#max_price').is(":focus") && event.key == "Enter"){
          var params = that.props.utility.extractParams();

          params = that.checkUrl(params);

          if ($("#max_price").val() === '' && params.hasOwnProperty('max_price')){
            delete params['max_price'];
          } if ($("#max_price").val() === '' && !params.hasOwnProperty('max_price')){
            // do nothing
          } else {
            params['max_price'] = $('#max_price').val().split('.').join(''); 
          }

          // call api
          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {
              that.props.poList.getPoList(params);
            });

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('maxPriceListWithPO',
                                   'Max Price List With PO',
                                   historyUrl);
        }
      });
    },

    // project type
    renderProjectTypeFilter: function(params){
      var that = this;
      
      $('#project-type-dropdown-menu').empty();

      var data = [
        { 'project_type': 'Capex' },
        { 'project_type': 'Opex'},
        { 'project_type': 'Bdd' },
      ];

      data.forEach(function(o) {
        var t = '<div class="item" data-value="' + o.project_type + '">'
          + o.project_type + '</div>';
        $('#project-type-dropdown-menu').append(t);
      });      
      $('#project-type-dropdown').dropdown(); 

      if (params['project_type'] !== undefined) {
        $('#project-type-dropdown').dropdown('set selected', params['project_type']);
      }

      this.bindProjectTypeFilter();
    },
    bindProjectTypeFilter: function(){
      var that = this;
      $('#project-type-dropdown').dropdown({
        onChange: function(value, text, $selectedItem){
          var params = that.props.utility.extractParams();          
          
          params['page'] = 1;
          that.props.poListTable.props.currentPage = params['page'];

          params['project_type'] = value; 
          params = that.checkUrl(params);

          if ($('[name=project_type]').val() === ''
              && params.hasOwnProperty('project_type')) {            
            delete params['project_type'];
          }

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('projectTypeListByUser',
                                   'Project Type List By User',
                                   historyUrl);

          that.props.poList.getPoList(params);
        }
      });
    },

    // fl data
    renderFlDataFilter: function(params){
      var that = this;
      
      $('#fl-data-dropdown-menu').empty();

      var data = [
        { 'fl_data': 'Open' },
        { 'fl_data': 'Partial GR'},
        { 'fl_data': 'New' },
      ];

      data.forEach(function(o) {
        var t = '<div class="item" data-value="' + o.fl_data + '">'
          + o.fl_data + '</div>';
        $('#fl-data-dropdown-menu').append(t);
      });      
      $('#fl-data-dropdown').dropdown(); 

      if (params['fl_data'] !== undefined) {
        $('#fl-data-dropdown').dropdown('set selected', params['fl_data']);
      }

      this.bindFlDataFilter();
    },
    bindFlDataFilter: function(){
      var that = this;
      $('#fl-data-dropdown').dropdown({
        onChange: function(value, text, $selectedItem){
          var params = that.props.utility.extractParams();          
          
          params['page'] = 1;
          that.props.poListTable.props.currentPage = params['page'];

          params['fl_data'] = value; 
          params = that.checkUrl(params);

          if ($('[name=fl_data]').val() === ''
              && params.hasOwnProperty('fl_data')) {            
            delete params['fl_data'];
          }

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('flDataListByUser',
                                   'Fl Data List By User',
                                   historyUrl);

          that.props.poList.getPoList(params);
        }
      });
    },

    // fl outs
    renderFlOutsFilter: function(params){
      var that = this;
      
      $('#fl-outs-dropdown-menu').empty();

      var data = [
        { 'fl_outs': 'Outstanding' },
        { 'fl_outs': 'Not Yet Due'},
      ];

      data.forEach(function(o) {
        var t = '<div class="item" data-value="' + o.fl_outs + '">'
          + o.fl_outs + '</div>';
        $('#fl-outs-dropdown-menu').append(t);
      });      
      $('#fl-outs-dropdown').dropdown(); 

      if (params['fl_outs'] !== undefined) {
        $('#fl-outs-dropdown').dropdown('set selected', params['fl_outs']);
      }

      this.bindFlOutsFilter();
    },
    bindFlOutsFilter: function(){
      var that = this;
      $('#fl-outs-dropdown').dropdown({
        onChange: function(value, text, $selectedItem){
          var params = that.props.utility.extractParams();          
          
          params['page'] = 1;
          that.props.poListTable.props.currentPage = params['page'];

          params['fl_outs'] = value; 
          params = that.checkUrl(params);

          if ($('[name=fl_outs]').val() === ''
              && params.hasOwnProperty('fl_outs')) {            
            delete params['fl_outs'];
          }

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('flOutsListByUser',
                                   'Fl Outs List By User',
                                   historyUrl);

          that.props.poList.getPoList(params);
        }
      });
    },


  };

  /* RESULT NUMBER */
  var resultNumberView = {
    props: {
      poListTable: null
    },

    template: "<p>Menampilkan <%= page %>-<%= limit %> dari <%= length %> Purchase Order <%= name %></p>",

    emptyResultTemplate: "<p>Tidak ada Purchase Order <%= name %></p>",

    setContext: function(params, response){
      var currentPage = this.props.poListTable.props.currentPage;
      var page = 1;
      var pageSize = 50;

      if (params.hasOwnProperty(limit)) {
        pageSize = params['limit'];
      }      

      var limit = response.data.per_page;

      if (currentPage !== 1) {
        page = pageSize * (currentPage - 1) + 1;
        limit = response.data.per_page + page - 1;
      }

      var name = '';

      return {
        length: response.data.total,
        name: name,
        page: page,
        limit: limit,
      };
    },


    render: function(params, response) {
      if (response.data.total > 0) {
        var x = this.setContext(params, response);    
        var t = _.template(this.template);
      } else {
        var x = this.setContext(params, response);    
        var t = _.template(this.emptyResultTemplate);
      }

      $('#count-po').empty();
      $('#count-po').append(t(x));
    },
  };

  /* Pagination View*/
  var paginationView = {
    render: function(response, cls) {
      var previous;
      if (response.data.prev_page_url === null) {
        previous = '<a class="disabled item" id="previous-page" disabled>';
      }
      else {
        previous = '<a class="item" id="previous-page">';
      }

      var next;
      if (response.data.next_page_url === null) {
        next = '<a class="disabled item" id="next-page" disabled>';
      } else {
        next = '<a class="item" id="next-page">';
      }

      var pagination =  previous + '< </a>'
        + '<div class="active item" id="current-page">' + cls.props.currentPage + '</div>'
        + next + '>' + '</a>';

      $(".pagination").empty();
      if (response.data.total !== 0) {
        $('.pagination').prepend(pagination);
      }
    }
  };


  /*PO list table view*/
  var poListTableView = {
    props: {
      utility: u,
      currentPage: 1,
      resultNumber: null,
      pagination: null
    },

    baseUrl: function() {
      return $('#base_url').val();
    },

    render: function(params, response){
      $('#po-container').empty();
    
      var template = $('#po-template').html();
      $('#po-container').append(template);    
      $("#po-table").DataTable().destroy();
      $("#po-table").empty();

      // get data
      // console.log(response.data.data);
      var data = response.data.data;
      response_page = data;

      // var today = moment().format("YYYY-MM-DD");

      var po_table = $('#po-table').DataTable({
        data: data,
        columns:[
          { title: 'Nomor PO', data: "nomor_po" },
          { title: 'Nomor PR', data: "nomor_pr" },
          { title: 'Item', data: "item" },
          { title: 'PO Date', data: "po_date" },
          { title: 'PID', data: "pid" },
          { title: 'User', data: "user" },
          { title: 'Ubis', data: "ubis" },
          { title: 'Nama Vendor', data: "nama_vendor" },
          { title: 'Project Type', data: "project_type" },
          { title: 'Total Harga', data: "total_harga",
            render: $.fn.dataTable.render.number( ',', '.', 0 ),
            'defaultContent': "-" },
          { title: 'FL Data', data: "fl_data" },
          { title: 'FL Outs', data: "fl_outs" },
          { title: 'Cut Off', data: "date_cutoff" },
          { title: 'Keterangan', data: "text" },

        ],

        pageLength: 50,
        scrollX: false,
        scrollCollapse: false,
        paging: true,    
        searching: false,
        orderable: false,
        bSort: false,
        info: false,
        lengthChange: false,
        retrieve: true,
      }).draw();

      this.props.resultNumber.render(params, response);
      this.props.pagination.render(response, this);

      response_page = response;

      var that = this;

      $('.pagination').on('click', '#next-page', function(e) {
        e.preventDefault();
        if (response_page.data.next_page_url !== null) {

          var next = that.props.currentPage + 1;
          that.props.currentPage = that.props.currentPage + 1;
          
          params['page'] = next;
          
          params['ordering'] = $('#sortBy').val();
          
          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {
            $('#po-table').empty();
            that.render(params, response);

            that.props.pagination.render(response, that);
            
            var nextUrl = that.props.utility.buildUrl(window.location.pathname,
                                                          params);
            window.history.pushState('poList', 'PO List', nextUrl);

            return;
          });
        }
      });


      $('.pagination').on('click', '#previous-page', function(e) {
        e.preventDefault();
        if (response_page.data.prev_page_url !== null) {
          var previous = that.props.currentPage - 1;
          that.props.currentPage = that.props.currentPage - 1;
          
          params['page'] = previous;
          
          params['ordering'] = $('#sortBy').val();
          
          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {
            $('#po-table').empty();
            that.render(params, response);
            that.props.pagination.render(response, that);

            var previousUrl = that.props.utility.buildUrl(window.location.pathname,
                                                          params);
            window.history.pushState('poList', 'PO List', previousUrl);

            return;
          });
        }
      });   

    },
  };

  /* PO LIST */
  var poListView = {
    props: {
      utility : u,
      filter: filterView,
      resultNumber: resultNumberView, 
      poListTable: poListTableView,
      pagination: paginationView,
    },

    baseUrl: function() {
      return $('#base_url').val();
    },

    bindSortDropdown: function() {
      var that = this;

      $('.ui.sort.dropdown').dropdown({
        onChange: function(value, text, $selectedItem) {
          var params = that.props.utility.extractParams();
          params['ordering'] = $('#sortBy').val();

          if (!params.hasOwnProperty('page')) {
            params['page'] = 1;      
          }
          that.props.poListTable.props.currentPage = params['page'];

          params = that.props.filter.checkUrl(params);

          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {            
            that.props.poListTable.render(params, response);
          });

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('poListSorted',
                                   'PO List Sorted',
                                   historyUrl);
        }
      });
    },
    renderSortDropdown: function(params) {
      $('#sortBy').dropdown('set selected', params['ordering']);
    },

    bindRowDropdown: function() {
      var that = this;

      $('.ui.compact.selection.dropdown').dropdown({
        onChange: function(value, text, $selectedItem) {
          var params = that.props.utility.extractParams();
          params['limit'] = $('#sortByRow').val();

          params['page'] = 1;

          that.props.poListTable.props.currentPage = params['page'];

          params = that.props.filter.checkUrl(params);

          $.get(that.baseUrl() + '/api/purchaseorder/list', params, function(response) {            
            that.props.poListTable.render(params, response);
          });

          // change url without reloading
          var historyUrl = that.props.utility.buildUrl(window.location.pathname,
                                                       params);
          window.history.pushState('poRowSorted',
                                   'PO Row Sorted',
                                   historyUrl);
        }
      });
    },
    renderRowDropdown: function(params) {
      $('#sortByRow').dropdown('set selected', params['limit']);
    },

    getPoList: function(params) {
      var that = this;
      
      $.get(this.baseUrl() + '/api/purchaseorder/list', params, function(response) {
        // console.log(response, '---response 1556---');
        that.props.poListTable.render(params, response);
      });
    },

    // default params when no parameter found in url
    buildParams: function(params) {
      if (!params.hasOwnProperty('page')) {
        params['page'] = 1;      
      }

      // this code block ensures whenever from product detail goes back to
      // product list current page in pagination is still correct
      this.props.poListTable.props.currentPage = params['page'];

      // by default, mitratel users want the product list sorted by lowest price
      if (!params.hasOwnProperty('ordering')) {
        params['ordering'] = 'total_harga';
      }

      if (!params.hasOwnProperty('limit')) {
        params['limit'] = 50;
      }

      return params;
    },

    initialize: function() {
      // TODO need to find a better way to pass object into another object
      this.props.filter.props.poListTable = this.props.poListTable;
      this.props.filter.props.poList = this;

      this.props.resultNumber.props.poListTable = this.props.poListTable;
      
      this.props.poListTable.props.resultNumber = this.props.resultNumber;
      this.props.poListTable.props.pagination = this.props.pagination;

      this.bindSortDropdown();
      this.bindRowDropdown();
    },

    render: function(){
      this.initialize();
      var params = this.props.utility.extractParams();

      params = this.buildParams(params);   
      this.getPoList(params);
      
      this.props.filter.render(params);

      this.renderSortDropdown(params);
      this.renderRowDropdown(params);
    }


  };

  // START FROM HERE !
  poListView.render();
  
});
```

* LIST BLADE
```
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>Purchase Order > Data List</title>

  <link rel="stylesheet" href="{{asset('public/bower_components/datatables.net-dt/css/jquery.dataTables.min.css')}}">

  <script rel="stylesheet" href="{{asset('public/bower_components/highcharts/css/highcharts.css')}}"></script>
  <style>
    .select-child:hover {
      cursor: pointer;
    }
    .ui.table.exa tr td {
      border-top: 0px !important;
    }
    .area-rate {
      width: 120px;
    }
    .regional-rate {
      width: 120px;
    }
  </style>
</head>

<body>
  @component('base')
  @endcomponent

  <div  class="ui main container" style="margin-top:6.5em;margin-bottom:5em;width:95%;">
    <h2 >Purchase Order - Data List <i class="grey info circle icon" data-content="Purchase Order Data List" data-position="right center"></i></h2>
    
    <div class="ui stackable grid">
      <!-- LEFT: FILTER -->
      <div class="three wide column">
        <!-- Reset Box -->
        <div class="ui secondary segment">
          <div class="ui grid">
            <div class="eight wide column"><b>FILTER</b></div>
              <div class="right aligned eight wide column">
                <a href="{{url('/po/list')}}">Reset</a>
              </div>
          </div>
        </div>

        <!-- Nomor -->
        <div class="ui segments">        
          <div class="ui segment">
            <p><b>Search Number</b></p>
            <div class="ui labeled input" style="width: 80%">
              <div class="ui label">No PO</div>
              <input type="long" placeholder="PO Number" name="po" id="po"/>  
            </div>
            <div class="ui labeled input" style="width: 80%; margin-top: 10px">
              <div class="ui label">No PR</div>
              <input type="long" placeholder="PR Number" name="pr" id="pr"/>
            </div>
            <div class="ui labeled input" style="width: 90%; margin-top: 10px">
              <div class="ui label"> PID </div>
              <input type="long" placeholder="PID" name="pid" id="pid"/>
            </div>
          </div>
        </div>

        <!-- options -->
        <div class="ui segments">

          <div class="ui segment">
            <p><b>User</b></p>
            <div class="ui fluid selection dropdown" id="user-dropdown">              
              <input id="user-hidden" type="hidden" name="user" value="">
              <div class="text" id="user-text">Semua User</div>
              <i class="dropdown icon"></i>
              <div class="menu" id="user-dropdown-menu"></div>
            </div>
          </div>

          <div class="ui segment">
            <p><b>Ubis</b></p>
            <div class="ui fluid selection dropdown" id="ubis-dropdown">              
              <input id="ubis-hidden" type="hidden" name="ubis" value="">
              <div class="text" id="ubis-text">Semua Ubis</div>
              <i class="dropdown icon"></i>
              <div class="menu" id="ubis-dropdown-menu"></div>
            </div>
          </div>

          <div class="ui segment">
            <p><b>Project Type</b></p>
            <div class="ui fluid selection dropdown" id="project-type-dropdown">              
              <input id="project-type-hidden" type="hidden" name="project-type" value="">
              <div class="text" id="project-type-text">Semua project type</div>
              <i class="dropdown icon"></i>
              <div class="menu" id="project-type-dropdown-menu"></div>
            </div>
          </div>

          <div class="ui segment">
            <p><b>FL Data</b></p>
            <div class="ui fluid selection dropdown" id="fl-data-dropdown">              
              <input id="fl-data-hidden" type="hidden" name="fl-data" value="">
              <div class="text" id="project-type-text">Semua fl data</div>
              <i class="dropdown icon"></i>
              <div class="menu" id="fl-data-dropdown-menu"></div>
            </div>
          </div>

          <div class="ui segment">
            <p><b>FL Outs</b></p>
            <div class="ui fluid selection dropdown" id="fl-outs-dropdown">              
              <input id="fl-outs-hidden" type="hidden" name="fl-outs" value="">
              <div class="text" id="fl-outs-text">Semua fl outs</div>
              <i class="dropdown icon"></i>
              <div class="menu" id="fl-outs-dropdown-menu"></div>
            </div>
          </div>

        </div>

        <!-- harga -->
        <div class="ui segments">        
          <div class="ui segment">
            <p><b>Harga</b></p>
            <div class="ui labeled input" style="width: 80%">
              <div class="ui label">Rp</div>
              <input type="long" placeholder="Minimum" name="min_price" id="min_price"/>  
            </div>
            <div class="ui labeled input" style="width: 80%; margin-top: 10px">
              <div class="ui label">Rp</div>
              <input type="long" placeholder="Maksimum" name="max_price" id="max_price"/>
            </div>
          </div>
        </div>
      </div>
      <!-- main content -->
      <div class="thirteen wide column">
        <div class="ui grid">
          <!-- sorting dan jumlah row -->
          <div class="thirteen wide column">  
            <div class="field sort-container" style="float:right;margin-left:20px;">
              <strong style="margin-right: 10px">Urutkan: </strong>
              <select class="ui sort dropdown" name="sortBy" id="sortBy">
                <option value="nomor_po">No. PO Terendah</option>
                <option value="-nomor_po">No. PO Tertinggi</option>
                <option selected="selected" value="total_harga">Harga Terendah</option>
                <option value="-total_harga">Harga Tertinggi</option>
              </select>
            </div> 

            <div style="float:right;">
              <strong style="margin-right: 10px">Tampilkan: </strong>
              <select class="ui compact selection dropdown" name="sortByRow" id="sortByRow">
                <option value="3">3</option>
                <option value="5">5</option>
                <option value="10">10</option>
                <option value="20">20</option>
                <option selected="selected" value="50">50</option>
                <option value="100">100</option>
              </select>
            </div>  
          </div>
        </div>
        <!-- total jumlah info -->
        <div class="column" id="count-po" style="margin-bottom: 10px"></div>  
        <!-- table po  -->
        <div id="po-container"></div>

      </div>
    </div>

  </div>

  <script type="text/template" id="po-template">
    <div class="po-table">
      <table id="po-table" class="ui celled table" style="width:100%;font-size: 11px">
        <thead>  
          <tr class="center aligned">
            <th>Nomor PO</th>
            <th>Line Item</th>
            <th>PO Date</th>
            <th>PID</th>
            <th>User</th>
            <th>Ubis</th>          
            <th>Nama Vendor</th>
            <th>Project Type/th>
            <th>Total Harga</th>
            <th>FL Data</th>
            <th>FL Outs</th>
            <th>Cutoff Date</th>
            <th>Text</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
    </div>
  </script>
  
</body>

</html>
```