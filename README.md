#include<stdio.h>
char pokracovat = 'a';
void soucet_vypocet()
{
    int soucet, cislo3 = 1;
    printf("Soucet\n");
    while (pokracovat == 'a' || pokracovat == 'A') {
        cislo3 = cislo3 + 1;
        soucet = 0;
        while (cislo3 != 0) {
            printf("Dalsi cislo: ");
            scanf("%d",&cislo3);
            soucet = soucet + cislo3;
        }
        printf("Výsledek je = %d\n",soucet);
        printf("Chcete pokracovat v mocninach? (Ano - a/Ne - n): \n");
        scanf(" %c",&pokracovat);
    }
    main();
}
void odcitani_vypocet()
{
    int odc, cislo4 = 1;
    printf("Odcitani\n");
    
    while (pokracovat == 'a' || pokracovat == 'A') {
        printf("Jaký je první číslo: ");
        scanf("%d",&odc);
        cislo4 = cislo4 + 1;
        while (cislo4 != 0) {
            printf("Dalsi cislo: ");
            scanf("%d",&cislo4);
            odc = odc - cislo4;
        }
        printf("Výsledek je = %d\n",odc);
        printf("Chcete pokracovat v mocninach? (Ano - a/Ne - n): \n");
        scanf(" %c",&pokracovat);
    }
    main();
}
void nasobeni_vypocet()
{}
void deleni_vypocet()
{}
void mocnina_vypocet()
{   
    while (pokracovat == 'a' || pokracovat == 'A') {
        unsigned long long cislo;
        int mocnina2 = 1, mocnina, i, cislo2;
        printf("Mocniny\n");
    
        printf("Zadej cislo: \n");
        scanf("%d",&cislo);
        printf("Zadej mocninu: \n");
        scanf("%d",&mocnina);
    
        cislo2 = cislo;
        printf("-----------------------\n");
    
        for (i = 2; i <= mocnina; i++) {
            mocnina2 = mocnina2 + 1;
            cislo = cislo*cislo2;
            printf("%d^%d - %llu\n",cislo2, mocnina2, cislo);
        }
        printf("Chcete pokracovat v mocninach? (Ano - a/Ne - n): \n");
        scanf(" %c",&pokracovat);
    }
    main();
}
int main()
{
    int vyber;
    printf("Kalkulačka 2025\n");
    printf("1/ Součet\n");
    printf("2/ Odčítání\n");
    printf("3/ Násobení\n");
    printf("4/ Dělení\n");
    printf("5/ Mocnina: \n");
    scanf("%d",&vyber);
    
    if (vyber == 1) {
        soucet_vypocet();
    } else if (vyber == 2) {
        odcitani_vypocet();
    } else if (vyber == 3) {
        nasobeni_vypocet();
    } else if (vyber == 4) {
        deleni_vypocet();
    } else if (vyber == 5) {
        mocnina_vypocet();
    } else{
            printf("Zkus znovu");
            main();
    }
    
    return 0;
}
