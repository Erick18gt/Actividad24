# Actividad de Laboratorio: Interoperabilidad y Carga Masiva de Datos

## Nombre: Erick Adrian Patzan Perez
## Carnet: 202502375
## Curso: Introducción a la Programación y Computación 2

---

# Parte 1: Evaluación Conceptual

## Tabla Comparativa

| Formato | Ventajas | Desventajas |
|----------|----------|-------------|
| CSV | Es ligero, rápido de procesar y fácil de leer. | No soporta estructuras jerárquicas ni tipos de datos complejos. |
| XML | Permite representar datos jerárquicos y es altamente estructurado y extensible. | Es más pesado, ocupa más espacio y su procesamiento es más lento. |

---

## 1. Diferencia entre Serialización y Deserialización

La **serialización** consiste en convertir un objeto de C# en un formato de intercambio como JSON para almacenarlo o enviarlo mediante una API.

La **deserialización** es el proceso contrario, donde un documento JSON recibido se convierte nuevamente en un objeto de C# utilizando la librería `System.Text.Json`.

---

## 2. Antipatrón N+1 y Batching

El problema **N+1** ocurre cuando se realiza una consulta o inserción en la base de datos por cada registro leído de un archivo masivo, provocando miles de operaciones innecesarias y disminuyendo el rendimiento de la aplicación.

La solución consiste en aplicar la estrategia **Batching**, almacenando temporalmente todos los registros en una colección y realizando una única inserción mediante `AddRange()` seguida de una sola llamada a `SaveChangesAsync()`.

---

# Parte 2: Implementación Práctica

## Desafío 1: Consumo de Endpoints y Deserialización

```csharp
using System;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;

public class Alumno
{
    public int Id { get; set; }
    public string Nombre { get; set; }
    public string Carrera { get; set; }
}

public class ApiService
{
    private readonly HttpClient _httpClient = new HttpClient();

    public async Task<Alumno?> ObtenerAlumnoAsync()
    {
        try
        {
            HttpResponseMessage response =
                await _httpClient.GetAsync("https://api.usac.edu/v1/alumnos");

            response.EnsureSuccessStatusCode();

            string json = await response.Content.ReadAsStringAsync();

            var options = new JsonSerializerOptions
            {
                PropertyNameCaseInsensitive = true
            };

            Alumno? alumno =
                JsonSerializer.Deserialize<Alumno>(json, options);

            return alumno;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
            return null;
        }
    }
}
```

---

## Desafío 2: Endpoint para Carga Masiva CSV

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;

[ApiController]
[Route("api/[controller]")]
public class AlumnosController : ControllerBase
{
    private readonly AppDbContext _context;

    public AlumnosController(AppDbContext context)
    {
        _context = context;
    }

    [HttpPost("carga-csv")]
    public async Task<IActionResult> CargarCsv(IFormFile archivo)
    {
        if (archivo == null || archivo.Length == 0)
        {
            return BadRequest("Archivo inválido.");
        }

        var alumnos = new List<Alumno>();

        using (var reader = new StreamReader(archivo.OpenReadStream()))
        {
            // Saltar encabezado
            await reader.ReadLineAsync();

            string? linea;

            while ((linea = await reader.ReadLineAsync()) != null)
            {
                var datos = linea.Split(',');

                var alumno = new Alumno
                {
                    Id = int.Parse(datos[0]),
                    Nombre = datos[1],
                    Carrera = datos[2]
                };

                alumnos.Add(alumno);
            }
        }

        await _context.Alumnos.AddRangeAsync(alumnos);
        await _context.SaveChangesAsync();

        return Ok("Carga masiva realizada correctamente.");
    }
}
```

---

# Parte 3: Referencia Bibliográfica

Facultad de Ingeniería, Universidad de San Carlos de Guatemala. (2026). *Sesión 20: Integración de Datos. Consumo de APIs Externas y Carga Masiva (CSV/XML).* Laboratorio del curso Introducción a la Programación y Computación 2. Guatemala.