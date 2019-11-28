# Right Syntax Coding

### 1. Indent using space must be four space.
```php
public.function.downloadFile($id)
{
....$course_syllabus.=.CourseSyllabus::find($id);
}
```


### 2. Namespace, laravel library, and third party library
Sort : 
1. Namespace
2. Controller
3. Models
4. Laravel Library
5. Third Party Library

```php
<?php
//namespace
namespace App\Http\Controllers\BackOffice;
.
// controller
use App\Http\Controllers\Controller;
.
// models
use App\Models\CourseClassSchedule;
.
// laravel package
use Illuminate\Http\Request;
use Illuminate\Support\Str;
use Auth;
use DB;
.
// third party library
use Carbon\Carbon;
.
.
class.DashboardController.extends.Controller
{

}
```


### 3. If else
```php
if.(true).{

}
else.{

}
```

### 4. Compact
```php
class.DashboardController.extends.Controller
{
    public.function.index().{
        $compact = compact(
            'courses',.'followerCount',.'followingCount',.'friendCount',
            'todo_lists',.'universityList',.'programList',.'semesterList',
            'courseList',.'defaultProgramList',.'defaultSemesterList',
            'defaultCourseList',.'dataChartCategories',.'dataChartSeries'
        );
        .
        return.view('backoffice.dashboard',.$compact);
    }
}
```

### 5. After comma must be one space
```php
$universityList.=.University::orderBy('university_name')
                      ->where('university_code',.'<>',.'hci')
                      ->where('university_code',.'<>',.'gkpnp')
                      ->where('is_active',.1)
                      ->get();
```

### 6. Code after `if` must be in new line
```php
if.($i->id_semester.==.$defaultSemesterList->id.&&.$i->grade_char.==.$grade).{
....return.true;
}
else.{
....return.false;
}
```

### 7. Comment multiline
```php
/*
....This value is the name of your application. This value is used when the
....framework needs to place the application's name in a notification or
....any other location as required by the application or its packages.
*/
```

### 8. No Leading Whitespace
```php
public.function.index() {
....$jsonCalendar.=.json_encode($arrCalendar);
....$jsonCourseCalendar.=.json_encode($arrCalendar);
.
....$compac.=.compact('jsonCourseCalendar',.'jsonCalendar');
.
....return.view('calendar.index',.$compact);
}
```

### 9. No Trailing Whitespace
```php
public.function.index().{
....$jsonCalendar.=.json_encode($arrCalendar);
....$jsonCourseCalendar.=.json_encode($arrCalendar);
.
....$compact.=compact('jsonCourseCalendar',.'jsonCalendar');
.
....return.view('calendar.index',.$compact);
}
```

### 10. New line before `return view`.
```php
public.function.index().{
....$jsonCalendar.=.json_encode($arrCalendar);
....$jsonCourseCalendar.=.json_encode($arrCalendar);
.
....$compact.=.compact('jsonCourseCalendar',.'jsonCalendar');
.
....return.view('calendar.index',.$compact);
}
```

### 11. Array

```php
$entry.=.[
....'id_student'.=>.$student_score_schedule[$i]['id_student'],
....'student_code'.=>.$student_score_schedule[$i]['student_code'],
....'student_name'.=>.$student_score_schedule[$i]['student_name']
];
```

### 12. With using variable
```php
public.function.activate(Request.$request).{
....$with = with('status',.'Activation email has been sent to your email');
....return redirect(route('activate-user'))->$with;
}
```

### 13. Stored in variable to make easy to understand
```php
if.(Auth::user()).{
....$tmpLocale = Auth::user()->id_language;
....$paramCode = SystemParam::where('param_type', 'language')
                 ....->where('id', $tmpLocale)->first()->param_code;
....$locale = $tmpLocale ? $paramCode : 'en';
}
```

```javascript
var.successLoadUser.=.(function(responses,.dataModel).{
....var.tableRows.=."";
....var.data.=.responses.data;
.
....for(i.=.0;.i.<.data.length;.i++).{
........data[i].university_name = data[i].university_name ? data[i].university_name : "";
........data[i].user_roles = data[i].user_roles ? data[i].user_roles : "";
.
........tableRows = tableRows +
        ...."<tr>" +
            ...."<td style='text-align: center;'>" + (responses.from + i) + "</td>" +
            ...."<td>" + data[i].name + "</td>" +
            ...."<td>" + data[i].username + "</td>" +
            ...."<td>" + data[i].email + "</td>" +
            ...."<td>" + data[i].university_name + "</td>" +
            ...."<td cell-format='social_account'>" + data[i].social_accounts + "</td>" +
            ...."<td cell-format='user_role'>" + data[i].user_roles + "</td>" +
            ...."<td style='text-align: center;'>" +
                ...."<div class='btn-group'>" +
                    ...."<button type='button'" +
                                 "class='btn btn-xs btn-default dropdown-toggle'" +
                                 "data-toggle='dropdown'>" +
                        ...."<i class='fa fa-bars'></i>" +
                    ...."</button>" +
                    ...."<ul class='dropdown-menu dropdown-menu-right' role='menu'>" +
                        ...."<li><a href='#' data-id='" + data[i].id + "' +
                                    "el-event='reset-password'" +
                                    "data-model='user'>Reset Password</a>"
                        ....</li>" +
                        ...."<li><a href='#' data-id='" + responses.data[i].id + "' +
                                    "data-toggle='modal' data-target='#user-modal'" +
                                    "modal-event='edit'" +
                                    "data-json='" + responses.data[i].data_json + "'" +
                                    "data-model='user'>Edit</a>" +
                        ...."</li>" +
                        ...."<li><a href='#' el-event='delete' data-id='" + responses.data[i].id + "'" +
                                    "data-model='user'>Delete</a>" +
                        ...."</li>" +
                    ...."</ul>" +
                ...."</div>" +
            ...."</td>" +
        ...."</tr>";
........
  }
```

### 14. Define PHP variable name with snakeCase
```php
$currentLevelMenu = count($menuArr[$i]->tree_code) / 2;
```


# Wrong Syntax Coding

### 1. if else without curly braces.

```php
if($student) $id_student = $student->id;
else $id_student = 0;
```

### 2. After `if` does not have a space

```php
if(Auth::guard('api')->user() || Auth::user()->school_info || session('school_info')) {
    ....
}
```

### 2. Leading Whitespace
```php
public.function.index().{
....$jsonCalendar.=.json_encode($arrCalendar);
....$jsonCourseCalendar.=.json_encode($arrCalendar);
....|
....$compact.=.compact('jsonCourseCalendar',.'jsonCalendar');
....|
....return.view('calendar.index',.$compact);
}
```

### 3. Trailing Whitespace
```php
public.function.index().{
....$jsonCalendar.=.json_encode($arrCalendar);...|
....$jsonCourseCalendar.=.json_encode($arrCalendar);......|
.
....$compact.=.compact('jsonCourseCalendar',.'jsonCalendar');
.
....return.view('calendar.index',.$compact);
}
```

### 4. With in single line
```php
public function activate(Request $request)
{
    return redirect(route('activate-user'))->$with(('status', 'Activation email has been sent to your email'));
}
```

### 5. Inline code without storing into variable, hard to understand
```php
if.(Auth::user()).{
    $tmpLocale = Auth::user()->id_language;
    $locale = $tmpLocale
              ? SystemParam::where('param_type', 'language')->where('id', $tmpLocale)->first()->param_code : 'en';
}
```

```javascript
var successLoadUser = (function(responses, dataModel) {
  var tableRows = "";

  for(i = 0; i < responses.data.length; i++) {
    responses.data[i].university_name = responses.data[i].university_name ? responses.data[i].university_name : "";
    responses.data[i].user_roles = responses.data[i].user_roles ? responses.data[i].user_roles : "";
    
    tableRows += "<tr>" +
                   "<td style='text-align: center;'>" + (responses.from + i) + "</td>" +
                   "<td>" + responses.data[i].name + "</td>" +
                   "<td>" + responses.data[i].username + "</td>" +
                   "<td>" + responses.data[i].email + "</td>" +
                   "<td>" + responses.data[i].university_name + "</td>" +
                   "<td cell-format='social_account'>" + responses.data[i].social_accounts + "</td>" +
                   "<td cell-format='user_role'>" + responses.data[i].user_roles + "</td>" +
                   "<td style='text-align: center;'>" +
                     "<div class='btn-group'>" +
                       "<button type='button' class='btn btn-xs btn-default dropdown-toggle' data-toggle='dropdown'>" +
                         "<i class='fa fa-bars'></i>" +
                       "</button>" +
                       "<ul class='dropdown-menu dropdown-menu-right' role='menu'>" +
                         "<li><a href='#' data-id='" + responses.data[i].id + "' el-event='reset-password' data-model='user'>Reset Password</a></li>" +
                         "<li><a href='#' data-toggle='modal' data-target='#user-modal' data-id='" + responses.data[i].id + "' modal-event='edit' data-json='" + responses.data[i].data_json + "' data-model='user'>Edit</a></li>" +
                         "<li><a href='#' el-event='delete' data-id='" + responses.data[i].id + "' data-model='user'>Delete</a></li>" +
                       "</ul>" +
                     "</div>" +
                   "</td>" +
                 "</tr>";
  }
```

### 6. Inconsistent define variable name
```php
$currentLevelmenu = count($menuArr[$i]->tree_code) / 2;
```

# Additional Rules
### - Maximum Length per line is 120 characters.
### - Always add new line for end of file.
