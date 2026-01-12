%zadanko 1 
liczba = input("podaj liczbę", "s");
tablica = [];
liczba = str2double(liczba); 
while mod(liczba, 2) ~= 0
    liczba = liczba - 1;
end
licznik = liczba - 2;
while licznik > 1 
    if mod(licznik, 2) == 0 
        tablica(end + 1) = licznik; 
    end
    licznik = licznik - 1; 
end
iloczyn = 1; 
for i = 1:length(tablica) 
    iloczyn = tablica(i) * iloczyn;
end
disp([iloczyn])
    
------------------------------------------

% Podział okna graficznego na dwa podokna
figure;

% Górne podokno
subplot(2, 1, 1);
x1 = linspace(0, 2*pi, 100);
y1_sin = sin(x1);
y1_cos = cos(x1);
plot(x1, y1_sin, 'b', 'DisplayName', 'sin(x)');
hold on;
plot(x1, y1_cos, 'r', 'DisplayName', 'cos(x)');
title('Funkcje sin(x) i cos(x)');
xlabel('x');
ylabel('y');
legend show;
grid on;

% Dolne podokno
subplot(2, 1, 2);
x2 = linspace(-4, 4, 100);
y2 = -x2.^2 + x2 + 2;
plot(x2, y2, 'g', 'DisplayName', 'y = -x^2 + x + 2');
title('Funkcja y = -x^2 + x + 2');
xlabel('x');
ylabel('y');
legend show;
grid on;

------------------------------------------
% Inicjalizacja zmiennych
x = 5; % Przykładowa wartość dla x
y = true; % Zmienna logiczna
datarand = rand(1, 10); % Generowanie losowych danych do wykresu

% Przykład instrukcji switch
switch x
    case 1
        disp('x jest jeden'); % Tłumaczenie na polski
    case 2
        disp('x jest dwa'); % Tłumaczenie na polski
    otherwise
        disp('x jest większe niż dwa'); % Tłumaczenie na polski
end

% Przykład instrukcji if
if x > 3 && y == true
    disp('działa'); % Wyświetlenie komunikatu, jeśli warunek jest spełniony (polski za "works")
else
    disp('nie działa'); % Wyświetlenie komunikatu, jeśli warunek nie jest spełniony (polski za "does not work")
end

% Przykład pętli while
count = 0; % Inicjalizacja licznika
while count < 5
    disp(['Licznik to: ', num2str(count)]); % Polski za "Count is:"
    count = count + 1; % Inkrementacja licznika
end

% Przykład pętli for
for i = 1:10
    disp(['Iteracja: ', num2str(i)]); % Polski za "Iteration:"
end
% Operacje na tablicy
meanValue = mean(data); % Obliczanie średniej wartości
disp(['Średnia wartość danych: ', num2str(meanValue)]); % Wyświetlenie średniej

maxValue = max(data); % Znalezienie maksymalnej wartości
disp(['Maksymalna wartość danych: ', num2str(maxValue)]); % Wyświetlenie maksymalnej wartości

minValue = min(data); % Znalezienie minimalnej wartości
disp(['Minimalna wartość danych: ', num2str(minValue)]); % Wyświetlenie minimalnej wartości
% Dodawanie i odejmowanie danych z tablicy
dataToAdd = [1, 2, 3, 4, 5]; % Przykładowe dane do dodania
data = data + dataToAdd; % Dodawanie danych do istniejącej tablicy
disp('Dane po dodaniu:'); % Polski za "Data after addition:"
disp(data); % Wyświetlenie danych po dodaniu

dataToSubtract = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1]; % Przykładowe dane do odjęcia
data = data - dataToSubtract; % Odejmowanie danych od istniejącej tablicy
disp('Dane po odjęciu:'); % Polski za "Data after subtraction:"
disp(data); % Wyświetlenie danych po odjęciu
% Sortowanie danych
sortedData = sort(data); % Sortowanie danych rosnąco
disp('Posortowane dane:'); % Polski za "Sorted data:"
disp(sortedData); % Wyświetlenie posortowanych danych

% Przepisywanie danych z pliku do tablicy
loadedData = load('datafile.mat'); % Ładowanie danych z pliku .mat
data = loadedData.data; % Zakładając, że dane są w polu 'data' w pliku


% Wyświetlanie danych
disp('Dane:'); % Polski za "Data:"
disp(data); % Wyświetlenie wygenerowanych losowych danych   


% Generowanie dodatkowych danych do wykresu
additionalData = rand(1, 10); % Generowanie dodatkowych losowych danych
data = [data, additionalData]; % Łączenie danych   

% Konwersja ciągu znaków na liczbę
stringValue = '42'; % Przykładowy ciąg znaków
numberValue = str2double(stringValue); % Konwersja ciągu na liczbę
disp(['Wartość liczby: ', num2str(numberValue)]); % Wyświetlenie przekonwertowanej wartości

% Przykładowe użycie funkcji factorize
numberToFactor = 28; % Przykładowa liczba do faktoryzacji
factors = factorize(numberToFactor); % Faktoryzacja liczby
disp(['Czynniki liczby ', num2str(numberToFactor), ': ', num2str(factors)]); % Wyświetlenie wyników faktoryzacji
