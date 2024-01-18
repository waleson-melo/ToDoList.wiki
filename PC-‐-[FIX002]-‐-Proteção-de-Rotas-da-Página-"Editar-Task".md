# 1. Issue a ser Corrigida:

**Número da Issue:** FIX002

**Descrição:** Ao mudar o ID de uma task pela URL podemos ter acesso a tasks de outros usuários. Neste caso podemos editar os dados.

# 2. Detalhes da Correção Proposta:

Implementar verificação do autor da task, para que apenas o proprietário tenha acesso e possa editar.

# 3. Benefícios da Correção:

Maior segurança nos dados, impedindo acesso de terceiros.

# 4. Justificativa:

A segurança é uma prioridade. Reforçar a proteção de rotas é essencial para prevenir acessos não autorizados, protegendo dados sensíveis e mantendo a integridade do sistema.

# 5. Procedimento de Implementação:

- Adicionar uma verificação de permissão ao solicitar os dados de uma Task, deve ser realizado na "Views" do app "Task", na classe "UpdateTask". Essa verificação pode ser feita comparando os dados de identificação do usuario logado com as informações da "Task", utilizando o campo "pk" e "user".
- Campos da Task:
```
from django.db import models
from django.contrib.auth.models import User


class Task(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE, null=True, blank=True)
    title = models.CharField(max_length=50)
    description = models.TextField(max_length=300, null=True, blank=True)
    complete = models.BooleanField(default=False)
    created = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title

    class Meta:
        ordering = ['complete']

```

- Classe responsável por realizar a alteração dos dados (Onde deve ser implementada a verificação):
```
class UpdateTask(LoginRequiredMixin, UpdateView):
    template_name = 'task_form.html'
    model = Task
    fields = ['title', 'description', 'complete']
    success_url = reverse_lazy('task-list')

    def get_context_data(self, **kwargs):
        context = super(UpdateTask, self).get_context_data(**kwargs)
        context['page_name'] = 'Atualizar Tarefa'

        return context
```