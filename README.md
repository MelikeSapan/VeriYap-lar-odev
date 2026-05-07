# VeriYap-lar-odev
1. SORU
Insertion Sort ve Selection Sort Algoritmalarının Karşılaştırılması:
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define SIZE 500

void insertionSort(int dizi[])
{
    int i, j, key;

    for(i = 1; i < SIZE; i++)
    {
        key = dizi[i];
        j = i - 1;

        while(j >= 0 && dizi[j] > key)
        {
            dizi[j + 1] = dizi[j];
            j--;
        }

        dizi[j + 1] = key;
    }
}

void selectionSort(int dizi[])
{
    int i, j, min, temp;

    for(i = 0; i < SIZE - 1; i++)
    {
        min = i;

        for(j = i + 1; j < SIZE; j++)
        {
            if(dizi[j] < dizi[min])
            {
                min = j;
            }
        }

        temp = dizi[i];
        dizi[i] = dizi[min];
        dizi[min] = temp;
    }
}

int main()
{
    int dizi1[SIZE];
    int dizi2[SIZE];
    int i;

    clock_t basla, bitir;

    srand(time(NULL));

    for(i = 0; i < SIZE; i++)
    {
        dizi1[i] = rand() % 1001;
        dizi2[i] = dizi1[i];
    }

    basla = clock();
    insertionSort(dizi1);
    bitir = clock();

    double insertionSure =
    (double)(bitir - basla) / CLOCKS_PER_SEC;

    basla = clock();
    selectionSort(dizi2);
    bitir = clock();

    double selectionSure =
    (double)(bitir - basla) / CLOCKS_PER_SEC;

    printf("Insertion Sort Calisma Suresi: %f saniye\n", insertionSure);
    printf("Selection Sort Calisma Suresi: %f saniye\n", selectionSure);
    return 0;
 {
 
 2.SORU
 Bir Büyük Bir Küçük Şeklinde Sıralama Algoritması:
 #include <stdio.h>

void sirala(int dizi[], int n)
{
    int i, j, temp;

    for(i = 0; i < n - 1; i++)
    {
        for(j = i + 1; j < n; j++)
        {
            if(dizi[i] < dizi[j])
            {
                temp = dizi[i];
                dizi[i] = dizi[j];
                dizi[j] = temp;
            }
        }
    }
}

int main()
{
    int dizi[] = {60,80,3,9,57,11};
    int n = 6;
    int i;

    sirala(dizi, n);

    printf("Bir buyuk bir kucuk siralama:\n");

    for(i = 0; i < n; i += 2)
    {
        printf("%d ", dizi[i]);

        if(i + 1 < n)
        {
            printf("%d ", dizi[n - 1 - i]);
        }
    }

    return 0;
}
3. SORU
Trie (Metin Ağacı) Veri Yapısı:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define ALFABE 26

typedef struct TrieNode
{
    struct TrieNode *children[ALFABE];
    int kelimeSonu;

}TrieNode;

TrieNode* yeniNode()
{
    TrieNode* node =
    (TrieNode*)malloc(sizeof(TrieNode));

    node->kelimeSonu = 0;

    for(int i = 0; i < ALFABE; i++)
    {
        node->children[i] = NULL;
    }

    return node;
}

void ekle(TrieNode* root, char* kelime)
{
    TrieNode* temp = root;

    for(int i = 0; kelime[i] != '\0'; i++)
    {
        int index = kelime[i] - 'a';

        if(temp->children[index] == NULL)
        {
            temp->children[index] = yeniNode();
        }

        temp = temp->children[index];
    }

    temp->kelimeSonu = 1;
}

int ara(TrieNode* root, char* kelime)
{
    TrieNode* temp = root;

    for(int i = 0; kelime[i] != '\0'; i++)
    {
        int index = kelime[i] - 'a';

        if(temp->children[index] == NULL)
        {
            return 0;
        }

        temp = temp->children[index];
    }

    return temp->kelimeSonu;
}

int main()
{
    TrieNode* root = yeniNode();

    ekle(root, "cat");
    ekle(root, "car");
    ekle(root, "can");

    if(ara(root, "car"))
    {
        printf("Kelime bulundu\n");
    }
    else
    {
        printf("Kelime bulunamadi\n");
    }

    return 0;
}      
    

    return 0;
}
