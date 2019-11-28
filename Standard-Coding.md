# Right Syntax Coding

### 1. Indent using space must be four space.
```php
public.function.downloadFile($id)
{
....$course_syllabus = CourseSyllabus::find($id);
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
            'courses',.'followerCount',.'followingCount',.'friendCount',.'todo_lists',.'universityList', 
            'programList',.'semesterList',.'courseList',.'defaultProgramList',
            'defaultSemesterList',.'defaultCourseList',.'dataChartCategories',.'dataChartSeries'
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
if($i->id_semester.==.$defaultSemesterList->id.&&.$i->grade_char.==.$grade).{
....return true;
}
else.{
....return false;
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
public function index() {
    $jsonCalendar = json_encode($arrCalendar);
    $jsonCourseCalendar = json_encode($arrCalendar);
....
    return view('calendar.index', compact('jsonCourseCalendar', 'jsonCalendar'));
}
```

### 9. No Trailing Whitespace
```php
public function index() {
    $jsonCalendar = json_encode($arrCalendar);..
    $jsonCourseCalendar = json_encode($arrCalendar);....

    return view('calendar.index', compact('jsonCourseCalendar', 'jsonCalendar'));
}
```

### 10. New line after `return view`.
```php
public function index() {
    $jsonCalendar = json_encode($arrCalendar);..
    $jsonCourseCalendar = json_encode($arrCalendar);....

    return view('calendar.index', compact('jsonCourseCalendar', 'jsonCalendar'));
}
```

# Wrong Syntax Coding

### if else
```php
if($student) $id_student = $student->id;
else $id_student = 0;
```

### Leading Whitespace

### Trailing Whitespace


# Additional Rules
### - Maximum Length per line is 120 characters.

