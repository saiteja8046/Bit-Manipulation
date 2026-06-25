#include <stdio.h>
#include <stdlib.h>
#include <string.h>

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */ 
#define HASH_SIZE 200003

typedef struct Node {
    long val, freq;
    struct Node* next;
} Node;

Node* table[HASH_SIZE];

int hash(long x) { return (x % HASH_SIZE + HASH_SIZE) % HASH_SIZE; }

long getFreq(long x) {
    int h = hash(x);
    Node* cur = table[h];
    while (cur) {
        if (cur->val == x) return cur->freq;
        cur = cur->next;
    }
    return 0;
}

void insert(long x) {
    int h = hash(x);
    Node* cur = table[h];
    while (cur) {
        if (cur->val == x) { cur->freq++; return; }
        cur = cur->next;
    }
    Node* node = (Node*)malloc(sizeof(Node));
    node->val = x; node->freq = 1; node->next = table[h];
    table[h] = node;
}

int main() {
    int N; long K;
    scanf("%d %ld", &N, &K);
    long arr[N];
    for (int i = 0; i < N; i++) scanf("%ld", &arr[i]);

    long count = 0;
    for (int i = 0; i < N; i++) {
        count += getFreq(arr[i] ^ K);
        insert(arr[i]);
    }
    printf("%ld\n", count);
    return 0;
}
