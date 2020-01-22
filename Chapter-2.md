* resources/views/hcm/base.blade.php

```
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="description" content="">
    <meta name="csrf-token" content="{{ csrf_token() }}">

    <title>@yield('title')</title>

    <link rel="icon" type="image/png" sizes="16x16" href="/images/favicon/dimension/favicon-16x16.png">
    <link rel="icon" type="image/png" sizes="32x32" href="/images/favicon/dimension/favicon-32x32.png">
    <link rel="icon" type="image/png" sizes="96x96" href="/images/favicon/dimension/favicon-96x96.png">
    <link rel="manifest" href="/images/favicon/dimension/manifest.json">

    <link rel="shortcut icon" type="image/x-icon" href="{{ asset('damel.ico') }}">
    <link rel="stylesheet" type="text/css"
      href="{{ asset('bower_components/semantic/dist/semantic.min.css') }}">
    <link rel="stylesheet" type="text/css"
      href="{{ asset('bower_components/semantic-ui-calendar/dist/calendar.min.css') }}">
    <link rel="stylesheet" type="text/css"
      href="{{ asset('bower_components/datatables.net-se/css/dataTables.semanticui.css') }}">
    <link rel="stylesheet" type="text/css"
      href="{{ asset('bower_components/toastr/toastr.min.css') }}">
    <link rel="stylesheet" type="text/css"
      href="{{ asset('bower_components/EasyAutocomplete/dist/easy-autocomplete.min.css') }}">
    <link rel="stylesheet" type="text/css"
      href="https://cdn.datatables.net/buttons/1.6.0/css/buttons.dataTables.min.css">
 

    <style>
      body {
        background-color: #f4f4f4;
      }
      .easy-autocomplete {
        margin-left: -39px;
      }
      #top-nav {
        background-color: white;
        z-index: 9999;
        padding-left: 20px;
        padding-right: 20px;
        /*color: white;*/
      }
      #content {
        margin-top: 5em;
        margin-bottom: -5em;
        width: 90%;
      }
      #unit-name {
         margin-left: 10px;
         font-size: 18px;
         font-weight: bold;
         background-color: #db2828;
         padding: 5px;
         color: white;
         border-radius: 3px
      }
      .menu-item {
        height: 100%
      }
      #bottom-nav {
        display: none;
      }
    </style>

    @yield('css')

  </head>

  <body>
    <!-- Top Navbar -->
    <div class="ui fixed secondary pointing menu" id="top-nav">
      <div class="menu">
        <a class="item" href="#" style="padding-left: 0; width: 220px">
          <img style="width: 60%; height: 60%" src="/images/logo_mitratel/Logo_fullcolor_CMYK_small_simple.png">
          <div id="unit-name">pms</div>
        </a>
        <a href="/hcm/dashboard"
           class="@yield('isActiveDashboardMenu') item menu-item">
          <i class="table icon"></i> Dashboard
        </a>
        <a href="/hcm/okr/list"
           class="@yield('isActiveOkrMenu') item menu-item">
          <i class="briefcase icon"></i> OKR
        </a>
        <a href="/hcm/notification"
           class="@yield('isActiveNotifMenu') item menu-item">
          <i class="bell icon"></i> Notification
        </a>
      </div>
      <div class="right menu">

        <div id="other-menu-dropdown" class="ui dropdown icon item menu-item">
          <i class="bars icon"></i>
          <div class="menu">
            <a class="item" href="/logout">Logout</a>
          </div>
        </div>
      </div>
    </div>

    @yield('content')

    <div id="bottom-nav">
      <div class="ui center aligned three column grid">
        <div class="column">
          <a href="/hcm/dashboard">
            <i class="table large @yield('isActiveDashboardResponsiveMenu') icon" style="margin-top: -3px; color: lightgrey"></i>
          </a>
        </div>
        <div class="column">
          <a href="/hcm/okr/list">
            <i class="briefcase large @yield('isActiveOkrResponsiveMenu') icon" style="margin-top: -3px; color: lightgrey"></i>
          </a>
        </div>
        <div class="column">
          <a href="/hcm/notification">
            <i class="bell large @yield('isActiveNotifResponsiveMenu') icon" style="margin-top: -3px; color: lightgrey"></i>
          </a>
        </div>
      </div>
    </div>

    <script src="{{ asset('bower_components/jquery/dist/jquery.min.js') }}"></script>
    <script src="{{ asset('bower_components/datatables.net/js/jquery.dataTables.min.js') }}"></script>
    <script src="{{ asset('bower_components/datatables.net-se/js/dataTables.semanticui.min.js') }}"></script>
    <script src="{{ asset('bower_components/semantic/dist/semantic.min.js') }}"></script>
    <script src="{{ asset('bower_components/semantic-ui-calendar/dist/calendar.min.js') }}"></script>
    <script src="{{ asset('bower_components/moment/min/moment.min.js') }}"></script>
    <script src="{{ asset('bower_components/moment/min/moment-with-locales.min.js') }}"></script>
    <script src="{{ asset('bower_components/toastr/toastr.min.js') }}"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-tokeninput/1.7.0/jquery.tokeninput.js"></script>
    <script src="{{ asset('bower_components/EasyAutocomplete/dist/jquery.easy-autocomplete.min.js') }}"></script>
    <script src="{{ asset('bower_components/datatables.net-buttons/js/dataTables.buttons.min.js')}}"></script>
    <script src="{{ asset('bower_components/datatables.net-buttons/js/buttons.flash.min.js')}}"></script>
    <script src="{{ asset('bower_components/datatables.net-buttons/js/buttons.html5.min.js')}}"></script>
    <script src="{{ asset('bower_components/jszip/dist/jszip.min.js')}}"></script>
    <script src="{{ asset('bower_components/izitoast/dist/js/iziToast.min.js') }}"></script>
    <script src="{{ asset('js/app.js')}}"></script>

    @yield('javascript')

      </body>
</html>
```


## Sample Creation Okr

* resources/hcm/okr/add.blade.php

```
<!doctype html>
@extends('hcm.base')

@section('css')
<style>
  @media only screen and (max-width: 768px) {
    #profile-sidebar {
      display: none;
    }
  }
</style>
@stop

@section('title','HCM - OKR List')
@section('isActiveOkrMenu', 'active')

@section('content')

    <div id="main" class="ui main container" style="margin-top: 6em; margin-bottom: 60px">
      <div class="ui mobile reversed stackable grid">
        @include('hcm.includes.sidebar')
        <div class="ten wide column">
          <input type="hidden" id="sisa-hari">
          <input type="hidden" id="sisa-hari-kr">
          <input type="hidden" id="check-bawahan" value="{{$checkbawahan}}">
        <div class="ui segment">
          <div class="ui header">Create OKR</div>
          <form class="ui form" id="register" name="register">
            @csrf
              <div class="field">
                <label>Related Indicator</label>
                <div class="ui corner labeled input">
                   <input placeholder="" id="related_inp" name="related_inp" type="text" required>
                   <div class="ui corner label">
                      <i class="asterisk icon"></i>
                    </div>
                </div>
              </div>

              <div class="field">
                <label>Objective</label>
                <div class="ui corner labeled input">
                  <input placeholder="" id="objective_inp" name="objective_inp" type="text" required>
                  <div class="ui corner label">
                    <i class="asterisk icon"></i>
                  </div>
                </div>
              </div>

              <div class="two fields">
                <div class="field">
                  <label>Output</label>
                  <div class="ui corner labeled input">
                    <input placeholder="" id="output_inp" name="output_inp" required>
                    <div class="ui corner label">
                      <i class="asterisk icon"></i>
                    </div>
                  </div>
                </div>
                <div class="field">
                  <label>Due Date</label>
                  <div class="ui calendar" id="date_due_date_output">
                    <div class="ui input left icon">
                      <i class="calendar icon"></i>
                      <div class="ui corner labeled input">
                        <input type="text" placeholder="Date/Time" id="due_date_output" name="due_date_output" required>
                        <div class="ui corner label">
                          <i class="asterisk icon"></i>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>



              <div class="field">
                <label>Interact With</label>
                <div class="ui fluid multiple search normal selection dropdown" id="list-user" required>
                  <input type="hidden" name="id_interact" id="id_interact" >
                  <input class="search" id="search-interact">
                 <!--  <i class="dropdown icon"></i> -->
                  <div class="default text" id="text-dropdown">Select</div>
                  <div class="menu" id="menu-user">
                  </div>
                </div>
                <label style="color: #b3b3b3;"><i>Please type at least 3 char for a person name. Also you can add more than one person for interact with.</i></label>
              </div>

              <div class="field" style="display: none;">
                <label>Supervisor</label>
                <div class="ui selection dropdown" id="spv-dropdown">
                  <input type="hidden" name="spv" id="spv">
                  <i class="dropdown icon"></i>
                  <div class="default text">Select Supervisor</div>
                  <div class="menu" id="spv-menu"></div>
                </div>

                <label style="color: #b3b3b3;"><i>please select one of supervisor to approve OKR</i></label>
              </div>


              <div class="fields">
                <div class="ten wide field">
                  <label>Key Result</label>
                  <div class="ui corner labeled input">
                    <input placeholder="" id="key_inp" name="key_inp[]" required>
                    <div class="ui corner label">
                      <i class="asterisk icon"></i>
                    </div>
                  </div>

                </div>
                <div class="five wide field">
                  <label>Due Date</label>
                  <div class="ui calendar datekr" id="date_due_date">
                    <div class="ui input left icon">
                      <i class="calendar icon"></i>
                      <div class="ui corner labeled input">
                        <input type="text" placeholder="Date/Time" id="due_date_kr_first" name="due_date[]" required>
                        <div class="ui corner label">
                          <i class="asterisk icon"></i>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <i class="big plus square icon" id="addKeyResult" style="color:green; margin-top: 24px;"></i>
              </div>

              <div class="field" >
                  <div class="ui negative hidden message" id="div-error-msg-create">
                    <i class="close icon"></i>
                    <div class="header">
                      Error !
                    </div>
                    <p id="error-msg-create-okr"></p>
                  </div>
              </div>


              <button type="submit" class="right ui primary labeled icon button" id="btn-create-okr">
                <i class="save icon"></i>
                Saved
              </button>


             <input type="hidden" name="_token" id="token" value="{{ csrf_token() }}">
             <input type="hidden" name="idUser" id="idUser" value="{{Session::get('with')}}">
             <input type="hidden" name="hak" id="hak" value="{{Session::get('hakakses')}}">


              <!-- <div class="ui submit button" id="btn-submit">Submit</div> -->
              <div class="ui error message"></div>
            </form>
        </div>

      </div>
    </div>

    <footer class="row">

    </footer>
  </div>

@stop

@section('javascript')
@stop

```



* resources/js/hcm/okr/add.js

```
import {
    formatCalender
  } from '../../utility/setCalender.js';
import {
    resetForm
  } from '../../utility/resetForm.js';
import {
    getMultipleData
  } from '../../utility/moduleOkr.js';
/*import {
    autoComplete
  } from '../../utility/autoComplete.js';
*/
  export default class OkrCreate {
    constructor() {
      this.bindDateDueDates();
      this.bindRestForm();
      this.bindDropDown();
      this.bindData();
     /* this.bindAutoComplete();*/
      this.getUserList();
      this.bindHakAkses();
      this.renderDropdownSpv();
    }

    bindDropDown() {
      $('.ui.dropdown').dropdown();
      $('#list-user').dropdown({
        maxSelections: 3,
        minCharacters: 3,
        fullTextSearch: true
      });
      $('#body-nya').css('display', '');
    }

    bindDateDueDates() {

     /* moment.locale('id');*/
      var today = new Date();
      $('#date_due_date_output').calendar({
        type: 'date',
        minDate: new Date(today.getFullYear(), today.getMonth(), today.getDate()),
        formatter: {
          date: function (date, settings) {
            if (!date) return '';
            var day = date.getDate();
            var month = date.getMonth() + 1;
            var year = date.getFullYear();
            return year + '-' + month + '-' + day;
          }
        },
        onChange: function (date, text) {
          var newValue = text;
         /* batesTanggal(newValue);*/
          var today = new Date();
          var now = moment(new Date()); //todays date
          var end = moment(text); // another date
          var duration = moment.duration(end.diff(now));
          var days = duration.days();
          var monthDifference = moment(end).diff(now, 'days');
          console.log(days);
          $('#sisa-hari').val(monthDifference+1);

          if ( $('.multiplekr').length > 0){
            $('.multiplekr').remove();
          }

          batesTanggal(monthDifference+1);



        }
      });

      /*var today = new Date();*/
      function batesTanggal(valTanggal) {
        var maxDateValue;
        var setMaxDate;
        if ($('#check-bawahan').val() == "kosong"){

          if (valTanggal > 7){
            maxDateValue=7;
          }else if(valTanggal <= 7) {
            maxDateValue=valTanggal;
          }
          setMaxDate = new Date(today.getFullYear(), today.getMonth(), today.getDate()+maxDateValue);

        }else{

          if (valTanggal > 29){
            maxDateValue=1;
            setMaxDate = new Date(today.getFullYear(), today.getMonth()+maxDateValue, today.getDate());
          }else if(valTanggal <= 29) {
            maxDateValue=valTanggal;
            setMaxDate = new Date(today.getFullYear(), today.getMonth(), today.getDate()+maxDateValue);
          }

        }


        $('.datekr').calendar({
          type: 'date',
          minDate: new Date(today.getFullYear(), today.getMonth(), today.getDate()),
          maxDate: setMaxDate,
          formatter: {
            date: function (date, settings) {
              if (!date) return '';
              var day = date.getDate();
              var month = date.getMonth() + 1;
              var year = date.getFullYear();
              return year + '-' + month + '-' + day;
            }
          },
          onChange(date, text, mode) {
             var newValue = text;
            /* batesTanggal(newValue);*/
             var today = new Date();
             var now = moment(new Date()); //todays date
             var end = moment(text); // another date
             var duration = moment.duration(end.diff(now));
             var days = duration.days();
            //  console.log(days+1);
             var n = $('#sisa-hari').val();
             var monthDifference = moment(end).diff(now, 'days');
             $('#sisa-hari-kr').val(n-(monthDifference+1));


          },

        });
      } //end function

    }

    bindRestForm() {
      resetForm('#btn-cancel', 'register');
    }

    renderDropdownSpv(){
      $.ajax({
        url: "/api/list/user/spv",
        method: "GET",
        cache: false,
        data:{
          iduser:$('#idUser').val(),
        },
        success: function (data) {


          var n;
          for (n = 0; n < data.totalUser; n++) {
            $('#spv-menu').append('\
              <div class="item" data-value="' + data.listUser[n]['id'] + '">' + data.listUser[n]['name'] + '</div>');
          }

          $('#spv').val(data.idAtasan[0]['id']);

          if (data.isHaveSpv[0]['atasan_nik'] != "-" || data.isHaveSpv[0]['atasan_nik'] != null){
            console.log(data);
            $('#spv-dropdown').dropdown({
              onChange: function (value, text, $selectedItem) {
                console.log(value);
              },
              forceSelection: false,
              selectOnKeydown: false,
              showOnFocus: false,
              maxSelections: 3,
              minCharacters : 3,
              fullTextSearch: true,
              on: "hover"
            });

            $('#spv-dropdown').dropdown("set selected",data.idAtasan[0]['id']);
          }


        },

      });
    }

   /* bindAutoComplete() {
      autoComplete('#interact_inp', '#idInteract');
    }*/

    bindData() {
      var gmd = new getMultipleData();
      gmd.addKeyResult(); //add multiple keyresult
      gmd.addInteractWith();
      gmd.hitBtn('Create OKR Successful!');
    }

    getUserList() {
      var a = $('#list-user > .search').length;

      $('#search-interact').on("keypress keyup blur",function(e){
        const n = $('#search-interact').val().length;
      });

      $.ajax({
        url: "/api/list/user",
        method: "GET",
        cache: false,
        data:{
          iduser:$('#idUser').val(),
        },
        success: function (data) {
          var n;
          for (n = 0; n < data.totalUser; n++) {
            $('#menu-user').append('\
              <div class="item" data-value="' + data.listUser[n]['id'] + '">' + data.listUser[n]['name'] + '</div>');
          }
        }
      });
    }

    bindHakAkses() {
      if ($('#hak').val() === "admin") {
        window.location = "../../hcm/dashboard";
      } else {}
    }


  }
```


* app/Http/Controllers/Hcm/Views/OkrCreateView.php

```
<?php

namespace App\Http\Controllers\Hcm\Views;

use Illuminate\Http\Request;
use App\Http\Controllers\Controller;

class OkrCreateView extends Controller
{
    public function get(Request $request)
    {
        return view('hcm.okr.add');
    }
}

```


// route/web.php

```
Route::get('/hcm/okr/create','Hcm\Views\OkrCreateView@get');
```



// resources/js/hcm/okr/create.js

```
import {
    formatCalender
  } from '../../utility/setCalender.js';
import {
    resetForm
  } from '../../utility/resetForm.js';
import {
    getMultipleData
  } from '../../utility/moduleOkr.js';
/*import {
    autoComplete
  } from '../../utility/autoComplete.js';
*/
  export default class OkrCreate {
    constructor() {
      this.bindDateDueDates();
      this.bindRestForm();
      this.bindDropDown();
      this.bindData();
     /* this.bindAutoComplete();*/
      this.getUserList();
      this.bindHakAkses();
      this.renderDropdownSpv();
    }

    bindDropDown() {
      $('.ui.dropdown').dropdown();
      $('#list-user').dropdown({
        maxSelections: 3,
        minCharacters: 3,
        fullTextSearch: true
      });
      $('#body-nya').css('display', '');
    }

    bindDateDueDates() {

     /* moment.locale('id');*/
      var today = new Date();
      $('#date_due_date_output').calendar({
        type: 'date',
        minDate: new Date(today.getFullYear(), today.getMonth(), today.getDate()),
        formatter: {
          date: function (date, settings) {
            if (!date) return '';
            var day = date.getDate();
            var month = date.getMonth() + 1;
            var year = date.getFullYear();
            return year + '-' + month + '-' + day;
          }
        },
        onChange: function (date, text) {
          var newValue = text;
         /* batesTanggal(newValue);*/
          var today = new Date();
          var now = moment(new Date()); //todays date
          var end = moment(text); // another date
          var duration = moment.duration(end.diff(now));
          var days = duration.days();
          var monthDifference = moment(end).diff(now, 'days');
          console.log(days);
          $('#sisa-hari').val(monthDifference+1);

          if ( $('.multiplekr').length > 0){
            $('.multiplekr').remove();
          }

          batesTanggal(monthDifference+1);



        }
      });

      /*var today = new Date();*/
      function batesTanggal(valTanggal) {
        var maxDateValue;
        var setMaxDate;
        if ($('#check-bawahan').val() == "kosong"){

          if (valTanggal > 7){
            maxDateValue=7;
          }else if(valTanggal <= 7) {
            maxDateValue=valTanggal;
          }
          setMaxDate = new Date(today.getFullYear(), today.getMonth(), today.getDate()+maxDateValue);

        }else{

          if (valTanggal > 29){
            maxDateValue=1;
            setMaxDate = new Date(today.getFullYear(), today.getMonth()+maxDateValue, today.getDate());
          }else if(valTanggal <= 29) {
            maxDateValue=valTanggal;
            setMaxDate = new Date(today.getFullYear(), today.getMonth(), today.getDate()+maxDateValue);
          }

        }


        $('.datekr').calendar({
          type: 'date',
          minDate: new Date(today.getFullYear(), today.getMonth(), today.getDate()),
          maxDate: setMaxDate,
          formatter: {
            date: function (date, settings) {
              if (!date) return '';
              var day = date.getDate();
              var month = date.getMonth() + 1;
              var year = date.getFullYear();
              return year + '-' + month + '-' + day;
            }
          },
          onChange(date, text, mode) {
             var newValue = text;
            /* batesTanggal(newValue);*/
             var today = new Date();
             var now = moment(new Date()); //todays date
             var end = moment(text); // another date
             var duration = moment.duration(end.diff(now));
             var days = duration.days();
            //  console.log(days+1);
             var n = $('#sisa-hari').val();
             var monthDifference = moment(end).diff(now, 'days');
             $('#sisa-hari-kr').val(n-(monthDifference+1));


          },

        });
      } //end function

    }

    bindRestForm() {
      resetForm('#btn-cancel', 'register');
    }

    renderDropdownSpv(){
      $.ajax({
        url: "/api/list/user/spv",
        method: "GET",
        cache: false,
        data:{
          iduser:$('#idUser').val(),
        },
        success: function (data) {


          var n;
          for (n = 0; n < data.totalUser; n++) {
            $('#spv-menu').append('\
              <div class="item" data-value="' + data.listUser[n]['id'] + '">' + data.listUser[n]['name'] + '</div>');
          }

          $('#spv').val(data.idAtasan[0]['id']);

          if (data.isHaveSpv[0]['atasan_nik'] != "-" || data.isHaveSpv[0]['atasan_nik'] != null){
            console.log(data);
            $('#spv-dropdown').dropdown({
              onChange: function (value, text, $selectedItem) {
                console.log(value);
              },
              forceSelection: false,
              selectOnKeydown: false,
              showOnFocus: false,
              maxSelections: 3,
              minCharacters : 3,
              fullTextSearch: true,
              on: "hover"
            });

            $('#spv-dropdown').dropdown("set selected",data.idAtasan[0]['id']);
          }


        },

      });
    }

   /* bindAutoComplete() {
      autoComplete('#interact_inp', '#idInteract');
    }*/

    bindData() {
      var gmd = new getMultipleData();
      gmd.addKeyResult(); //add multiple keyresult
      gmd.addInteractWith();
      gmd.hitBtn('Create OKR Successful!');
    }

    getUserList() {
      var a = $('#list-user > .search').length;

      $('#search-interact').on("keypress keyup blur",function(e){
        const n = $('#search-interact').val().length;
      });

      $.ajax({
        url: "/api/list/user",
        method: "GET",
        cache: false,
        data:{
          iduser:$('#idUser').val(),
        },
        success: function (data) {
          var n;
          for (n = 0; n < data.totalUser; n++) {
            $('#menu-user').append('\
              <div class="item" data-value="' + data.listUser[n]['id'] + '">' + data.listUser[n]['name'] + '</div>');
          }
        }
      });
    }

    bindHakAkses() {
      if ($('#hak').val() === "admin") {
        window.location = "../../hcm/dashboard";
      } else {}
    }


  }
```



* resources/js/app.js

```
require('./bootstrap');

import OkrCreate from './hcm/okr/Create';


class BaseView {
  constructor() {
    this.bindSidebar();
  }

  bindSidebar() {
    $('.sidebar-btn').click(function() {
      $('.ui.sidebar').sidebar('toggle');
    });
  }
}



// get last segment url (ex: "km")
let menu = window.location.pathname.split("/").pop();

switch (menu) {
case 'create':
    new OkrCreate();
    break;
}


```

* webpack.mix.js

```
const mix = require('laravel-mix');


mix.js('resources/js/app.js', 'public/js')
```