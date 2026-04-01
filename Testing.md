# Пример локальных тестов

Ниже приведены простые тесты для проверки работы библиотеки с использованием **MSTest**.

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using LibraryIntigersAndRealNumbers;

namespace LibraryTests
{
    [TestClass]
    public class WorkWithNumbersTests
    {
        private readonly WorkWithNumbers numbers = new();

        [TestMethod]
        public void RoundNumber_Test()
        {
            var result = numbers.RoundNumber(4.6);
            Assert.AreEqual(5, result);
        }

        [TestMethod]
        public void ModuleNumber_Test()
        {
            var result = numbers.ModuleNumber(-10);
            Assert.AreEqual(10, result);
        }

        [TestMethod]
        public void CheckParity_Test()
        {
            var result = numbers.CheckParity(8);
            Assert.IsTrue(result);
        }

        [TestMethod]
        public void Range_Test()
        {
            var result = numbers.IsInRange(5, 1, 10);
            Assert.IsTrue(result);
        }

        [TestMethod]
        public void Pow_Test()
        {
            var result = numbers.PowNumber(2, 3);
            Assert.AreEqual(8, result);
        }
    }
}
```

---
