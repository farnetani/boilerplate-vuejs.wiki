```
var  AIndex, AFocusedIndex: integer;
begin
  // Para salvar a posição do Grid
  AFocusedIndex := dbgridServicos.Controller.FocusedRowIndex;
  AIndex := dbgridServicos.Controller.TopRowIndex;
...

  dbgridServicos.Controller.FocusedRowIndex := AFocusedIndex;
  dbgridServicos.Controller.TopRowIndex := AIndex;
end;
```