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

### 5. Do not use variable, hard to understand
```php
if.(Auth::user()).{
    $tmpLocale = Auth::user()->id_language;
    $locale = $tmpLocale
              ? SystemParam::where('param_type', 'language')->where('id', $tmpLocale)->first()->param_code : 'en';
}
```

### 6. Inconsistent define variable name
```php
$currentLevelmenu = count($menuArr[$i]->tree_code) / 2;
```

# Additional Rules
### - Maximum Length per line is 120 characters.
### - Always add new line for end of file.
