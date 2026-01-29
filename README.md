# Imers-o_dados_Python
Projeto criado juntamente com os professores do imersão em dados python da Alura
```python
import pandas as pd
```

```python
df = pd.read_csv("https://raw.githubusercontent.com/guilhermeonrails/data-jobs/refs/heads/main/salaries.csv")
```

```python
df.head()
```

```python
df.info()
```

```python
df.describe()
```

```python
df.shape
```

```python
linhas, colunas = df.shape[0], df.shape[1]
print('Linhas:', linhas)
print('Colunas:', colunas)
```

```python
df.columns
```

```python
# Dicionário de renomeação
novos_nomes = {
    'work_year': 'ano',
    'experience_level': 'senioridade',
    'employment_type': 'contrato',
    'job_title': 'cargo',
    'salary': 'salario',
    'salary_currency': 'moeda',
    'salary_in_usd': 'usd',
    'employee_residence': 'residencia',
    'remote_ratio': 'remoto',
    'company_location': 'empresa',
    'company_size': 'tamanho_empresa'
}

# Aplicando renomeação
df.rename(columns=novos_nomes, inplace=True);

# Verificando resultado
df.head()
```

```python
# O método .value_counts() serve para contar quantas vezes cada valor único aparece em uma coluna.
df['senioridade'].value_counts()
```

```python
df['contrato'].value_counts()
```

```python
df['remoto'].value_counts()
```

```python
df['tamanho_empresa'].value_counts()
```

```python
senioridade = {
    'SE': 'senior',
    'MI': 'pleno',
    'EN': 'junior',
    'EX': 'executivo'
}
df['senioridade'] = df['senioridade'].replace(senioridade)
df['senioridade'].value_counts()
```

```python
contrato = {
    'FT': 'integral',
    'PT': 'parcial',
    'CT': 'contrato',
    'FL': 'freelancer'
}
df['contrato'] = df['contrato'].replace(contrato)
df['contrato'].value_counts()
```

```python
tamanho_empresa = {
    'L': 'grande',
    'S': 'pequena',
    'M':	'media'

}
df['tamanho_empresa'] = df['tamanho_empresa'].replace(tamanho_empresa)
df['tamanho_empresa'].value_counts()
```

```python
mapa_trabalho = {
    0: 'presencial',
    100: 'remoto',
    50: 'hibrido'
}

df['remoto'] = df['remoto'].replace(mapa_trabalho)
df['remoto'].value_counts()
```

```python
df.head()
```

```python
df.describe(include='object')
```

```python
df.isnull()
```

```python
df.head()
```

```python
df.isnull().sum()
```

```python
df ['ano'].unique()
```

```python
df[df.isnull().any(axis=1)]
```

```python
import numpy as np

df_salarios = pd.DataFrame({
    'nome': ['João', 'Maria', 'Pedro', 'Ana', 'Nídia'],
    'salario': [5000, 6000, np.nan, np.nan, 50000]
})

# calcula a média salarial e substitui os nulos pela média e arredonda os valores

df_salarios['salario_media']= df_salarios['salario'].fillna(df_salarios['salario'].mean().round(2))

'''calcula a mediana salarial e substitui os nulos pela mediana'''

df_salarios['salario_mediana']= df_salarios['salario'].fillna(df_salarios['salario'].median())

df_salarios
#
```

```python
df_temperaturas = pd.DataFrame({
    'Dia': ['segunda', 'terça', 'quarta', 'quinta', 'sexta'],
    'temperatura': [30, 32, np.nan, np.nan, 33]
})
df_temperaturas['preenchido_ffill'] = df_temperaturas['temperatura'].ffill()
df_temperaturas
```

```python
df_temperaturas = pd.DataFrame({
    'Dia': ['segunda', 'terça', 'quarta', 'quinta', 'sexta'],
    'temperatura': [30, 32, np.nan, np.nan, 33]
})
df_temperaturas['preenchido_bfill'] = df_temperaturas['temperatura'].bfill()
df_temperaturas
```

```python
df_cidades = pd.DataFrame({
    'Nome': ['João', 'Maria', 'Pedro', 'Ana', 'Nídia'],
    'Cidade': ['São Paulo', np.nan, np.nan, 'Rio de Janeiro', 'Fortaleza']
})
df_cidades['cidade_preenchida'] = df_cidades['Cidade'].fillna('não informado')
df_cidades
```

```python
df_limpo = df.dropna()
```

```python
df_limpo.isnull().sum()
```

```python
df_limpo.head()
```

```python
df_limpo.info()
```

```python
df_limpo = df_limpo.assign(ano = df_limpo['ano'].astype('int64'))
```

```python
df_limpo.head()
```

```python
df_limpo['senioridade'].value_counts().plot(kind='bar', title= 'Distribuição de senioridade')
```

```python
import seaborn as sns
```

```python
sns.barplot(data=df_limpo, x='senioridade', y='usd')
```

```python
import matplotlib.pyplot as plt
```

```python
plt.figure(figsize=(8, 5))
sns.barplot(data=df_limpo, x='senioridade', y='usd')
plt.title('Salario médio por nível de senioridade')
plt.xlabel('Senioridade')
plt.ylabel('Salário médio anual (USD)')
plt.show()
```

```python
df_limpo.groupby('senioridade')['usd'].mean().sort_values(ascending=False)
```

```python
ordem=df_limpo.groupby('senioridade')['usd'].mean().sort_values(ascending=True).index
```

```python
ordem
```

```python
plt.figure(figsize=(8, 5))
sns.barplot(data=df_limpo, x='senioridade', y='usd', order=ordem)
plt.title('Salario médio por nível de senioridade')
plt.xlabel('Senioridade')
plt.ylabel('Salário médio anual (USD)')
plt.show()
```

```python
plt.figure(figsize=(10,5))
sns.histplot(df_limpo['usd'], bins = 50, kde=True)
plt.title('Distribuição dos salários anuais')
plt.xlabel('Salário em (USD)')
plt.ylabel('Frequência')
plt.show()
```

```python
plt.figure(figsize=(8,5))
sns.boxplot(x=df_limpo['usd'])
plt.title('Boxplot salário')
plt.xlabel('Salário em (USD)')
plt.show()
```

```python
ordem_senioridade = ['junior', 'pleno', 'senior', 'executivo']
plt.figure(figsize=(8,5))
sns.boxplot(x='senioridade', y='usd', data=df_limpo, order=ordem_senioridade)
plt.title('Boxplot da distribuição por senioridade')
plt.xlabel('Salário em (USD)')
plt.show()
```

```python
ordem_senioridade = ['junior', 'pleno', 'senior', 'executivo']
plt.figure(figsize=(8,5))
sns.boxplot(x='senioridade', y='usd', data=df_limpo, order=ordem_senioridade, palette='Set2', hue='senioridade')
plt.title('Boxplot da distribuição por senioridade')
plt.xlabel('Salário em (USD)')
plt.show()
```

```python
import plotly.express as px
```

```python

```

```python
df_media_senioridade = df_limpo.groupby('senioridade')['usd'].mean().sort_values(ascending=False).reset_index()

fig = px.bar(
    df_media_senioridade,
    x='senioridade',
    y='usd',
    title='Média Salarial por Senioridade',
    labels={'senioridade': 'Nível de Senioridade', 'usd': 'Média Salarial Anual (USD)'},
    category_orders={'senioridade': ordem_senioridade}
)

fig.show()
```

```python
remoto_contagem = df_limpo['remoto'].value_counts().reset_index()
remoto_contagem.columns = ['tipo_trabalho','quantidade']

fig = px.pie(remoto_contagem,
             names= 'tipo_trabalho',
             values= 'quantidade',
             title= 'Proporção de tipos de trabalho',
)


fig.show()
```

```python
remoto_contagem = df_limpo['remoto'].value_counts().reset_index()
remoto_contagem.columns = ['tipo_trabalho','quantidade']

fig = px.pie(remoto_contagem,
             names= 'tipo_trabalho',
             values= 'quantidade',
             title= 'Proporção de tipos de trabalho',
             hole=0.5
)


fig.show()
```

```python
remoto_contagem = df_limpo['remoto'].value_counts().reset_index()
remoto_contagem.columns = ['tipo_trabalho','quantidade']

fig = px.pie(remoto_contagem,
             names= 'tipo_trabalho',
             values= 'quantidade',
             title= 'Proporção de tipos de trabalho',
             hole=0.5
)

fig.update_traces(textinfo='percent+label')
fig.show()
```

```python
# Filtrar o DataFrame para incluir apenas cargos de 'Data Scientist'
df_data_science = df_limpo[df_limpo['cargo'] == 'Data Scientist']

# Calcular a média salarial por país para Data Scientists
df_media_pais = df_data_science.groupby('empresa')['usd'].mean().sort_values(ascending=False).reset_index()

# Criar o gráfico de barras com Plotly Express
fig = px.bar(
    df_media_pais,
    x='empresa',
    y='usd',
    title='Média Salarial para Data Scientists por País (USD)',
    labels={'empresa': 'País da Empresa', 'usd': 'Média Salarial Anual (USD)'},
    template='plotly_white'
)

fig.update_layout(xaxis_title_text='País da Empresa', yaxis_title_text='Média Salarial Anual (USD)')

fig.show()
```
