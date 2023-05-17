- 추천된 todo 목록 클릭 시 기존 todo 목록에 추가가 되고, input에 입력했던 내용들이 초기화 될 수 있도록 하였습니다. 
- todo 등록 시 기존에 사용되던 `handleSubmit` 함수에 두번째 인자로 todoText를 받아 재사용 될 수 있도록 했습니다. 


```tsx

/* Main.tsx */

// handleSubmit: 폼 제출 시 처리 함수
  const handleSubmit = useCallback(
    async (e: React.FormEvent, todoText: string) => {
      e.preventDefault();
      if (isLoading) return;
      // 두번째 인자인 todoText를 이용해 여러 컴포넌트에서 사용할 수 있도록 함
      const trimmed = todoText.trim(); 
      if (!trimmed) return alert('Please write something');
      setIsLoading(true);
      const newItem = { title: trimmed };
      const { data } = await createTodo(newItem);
      if (data) {
        setTodoListData(prev => [...prev, data]);
      }

      setInputText(''); // inputText 초기화 진행
      setIsLoading(false);
      setIsFocused(false);
    },
    [isLoading]
  );


```