아래 코드에서  
```python
class ChoiceInline([여기]):
```
[여기] 부분에,  
  
*   **admin.StackedInline** 을 넣으면  
```python
from django.contrib import admin
from polls.models import Question, Choice

class ChoiceInline(admin.StackedInline):
    model = Choice
    extra = 2

class QuestionAdmin(admin.ModelAdmin):
    inlines = [ChoiceInline]   # Choice 모델 클래스 같이 보기

admin.site.register(Question, QuestionAdmin)
admin.site.register(Choice)
```  
![image](https://user-images.githubusercontent.com/57959060/100922374-28d25d00-3521-11eb-9198-aa19c3d962b9.png)
  
*  **admin.TabularInline** 을 넣으면  
```python
from django.contrib import admin
from polls.models import Question, Choice

class ChoiceInline(admin.TabularInline):
    model = Choice
    extra = 2

class QuestionAdmin(admin.ModelAdmin):
    inlines = [ChoiceInline]   # Choice 모델 클래스 같이 보기

admin.site.register(Question, QuestionAdmin)
admin.site.register(Choice)
```  
![image](https://user-images.githubusercontent.com/57959060/100922214-f7f22800-3520-11eb-855a-452edee8d00c.png)
  
와 같이 편집방식을 변경할 수 있다.